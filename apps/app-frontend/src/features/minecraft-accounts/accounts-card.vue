<template>
	<div
		v-if="accounts.length === 0"
		class="flex flex-col gap-3 bg-button-bg border border-solid border-surface-5 rounded-xl p-3 mt-2"
	>
		<span>{{ formatMessage(messages.notSignedIn) }}</span>
		<!-- BEGIN: This code block modified by AstralRinth -->
		<Button type="colored" color="brand" @click="showAccountLoginModal">
			<span class="inline-flex items-center gap-2">
				<PlusIcon />
				{{ formatMessage(messages.addAccount) }}
			</span>
		</Button>
		<!-- END: This code block modified by AstralRinth -->
	</div>
	<Accordion
		v-else
		class="w-full mt-2 bg-button-bg border border-solid border-surface-5 rounded-xl overflow-clip"
		button-class="account-select w-full bg-transparent px-3 py-2 border-0 rounded-xl cursor-pointer hover:bg-surface-4"
		:open-by-default="false"
	>
		<template #title>
			<div class="flex gap-2 w-full min-w-0">
				<Avatar
					size="36px"
					:src="
						selectedAccount
							? avatarUrl
							: 'https://launcher-files.modrinth.com/assets/steve_head.png'
					"
				/>
				<div class="flex flex-col items-start w-full min-w-0">
					<span class="truncate w-full text-left">
						<span class="inline-flex items-center gap-1 min-w-0">
							<component
								:is="getAccountType(selectedAccount)"
								v-if="selectedAccount && getAccountType(selectedAccount)"
								class="vector-icon shrink-0"
							/>
							<span class="truncate">
								{{
									selectedAccount
										? selectedAccount.profile.name
										: formatMessage(messages.selectAccount)
								}}
							</span>
						</span>
					</span>
					<span class="text-secondary text-xs">{{ formatMessage(messages.minecraftAccount) }}</span>
				</div>
			</div>
		</template>
		<div class="bg-button-bg p-2 border-0 border-t border-solid border-surface-5">
			<template v-if="accounts.length > 0">
				<div
					v-for="account in accounts"
					:key="account.profile.id"
					class="flex gap-1 items-center rounded-lg mb-1"
					:class="{
						'bg-brand-highlight': selectedAccount?.profile.id === account.profile.id,
					}"
				>
					<button
						type="button"
						class="account-select flex items-center flex-shrink flex-grow gap-2 p-2 border-0 rounded-lg bg-transparent cursor-pointer min-w-0 text-left hover:bg-surface-4"
						:aria-pressed="selectedAccount?.profile.id === account.profile.id"
						@click="setAccount(account)"
					>
						<RadioButtonCheckedIcon
							v-if="selectedAccount && selectedAccount.profile.id === account.profile.id"
							class="w-5 h-5 text-brand shrink-0"
						/>
						<RadioButtonIcon v-else class="w-5 h-5 text-secondary shrink-0" />
						<Avatar :src="getAccountAvatarUrl(account)" size="24px" />
						<p
							class="m-0 truncate min-w-0 inline-flex items-center gap-1"
							:class="
								selectedAccount && selectedAccount.profile.id === account.profile.id
									? 'text-contrast font-semibold'
									: 'text-primary'
							"
						>
							<component
								:is="getAccountType(account)"
								v-if="getAccountType(account)"
								class="vector-icon shrink-0"
							/>
							<span class="truncate">{{ account.profile.name }}</span>
						</p>
					</button>
					<IconButton
						v-tooltip="formatMessage(messages.removeAccount)"
						type="quiet"
						color="red"
						interaction="filled"
						:circular="false"
						:label="formatMessage(messages.removeAccount)"
						class="mr-1 !text-secondary"
						@click="logout(account.profile.id)"
					>
						<TrashIcon />
					</IconButton>
				</div>
			</template>
			<div class="flex flex-col gap-2 pt-2">
				<Button type="colored" color="brand" @click="showAccountLoginModal">
					<span class="inline-flex items-center gap-2">
						<PlusIcon />
						{{ formatMessage(messages.addAccount) }}
					</span>
				</Button>
			</div>
		</div>
	</Accordion>
	<AccountsInputModals
		ref="accountsInputModals"
		:offline-login-disabled="offlineLoginDisabled"
		:offline-player-name="offlinePlayerName"
		:login-disabled="loginDisabled"
		:external-auth-disabled="externalAuthDisabled"
		:external-auth-providers="externalAuthProviders"
		@login-microsoft="login"
		@login-external="addExternalProfile"
		@submit-offline="addOfflineProfile"
		@update:offline-player-name="offlinePlayerName = $event"
	/>
	<AccountsErrorModals
		ref="accountsErrorModals"
		:max-offline-player-name-length="maxOfflinePlayerNameLength"
		:min-offline-player-name-length="minOfflinePlayerNameLength"
		:name-exp="nameExp"
		@retry-offline="retryAddOfflineProfile"
	/>
</template>

<script setup lang="ts">
import {
	MicrosoftIcon,
	OfflineIcon,
	PlusIcon,
	RadioButtonCheckedIcon,
	RadioButtonIcon,
	TrashIcon,
} from '@modrinth/assets'
import {
	Accordion,
	Avatar,
	Button,
	defineMessages,
	IconButton,
	injectNotificationManager,
	useVIntl,
} from '@modrinth/ui'
import type { Ref } from 'vue'
import { computed, onMounted, onUnmounted, ref } from 'vue'

import AccountsErrorModals from '@/components/ui/astralrinth/accounts/error/AccountsErrorModals.vue'
import AccountsInputModals from '@/components/ui/astralrinth/accounts/input/AccountsInputModals.vue'
import { useAppEvent } from '@/composables/use-app-event'
import { handleSevereError } from '@/composables/use-error.js'
import {
	get_default_user,
	login as login_flow,
	offline_login,
	remove_user,
	set_default_user,
	users,
} from '@/helpers/auth'
import type { Skin } from '@/helpers/skins'
import { get_available_skins } from '@/helpers/skins'
import {
	externalAuthProviders,
	getExternalAuthProvider,
	loadExternalAuthProviders,
	type MinecraftCredential,
	useExternalAuthentication,
} from '@/models/astralrinth/authentication'
import { renderSkinHead } from '@/platform/app-lib/skins/commands'

const { formatMessage } = useVIntl()
const { handleError } = injectNotificationManager()

const emit = defineEmits<{
	change: []
}>()

type AccountsInputModalsHandle = {
	hideAuth: () => void
	hideOffline: () => void
	showAuth: () => void
	showOffline: () => void
}

type AccountsErrorModalsHandle = {
	hideInputOfflineError: () => void
	showInputOfflineError: () => void
	showUnexpectedError: () => void
}

const offlineLoginCooldownMs = 1000
const minOfflinePlayerNameLength = 3
const maxOfflinePlayerNameLength = 20
const nameExp = 'a-zA-Z0-9_'
const nameRegex = new RegExp(`^[${nameExp}]+$`)

const accounts: Ref<MinecraftCredential[]> = ref([])
const loginDisabled = ref(false)
const offlineLoginDisabled = ref(false)
const defaultUser = ref<string | undefined>()
const equippedSkin = ref<Skin | null>(null)
const equippedHeadUrl = ref<string>()
let headRequest = 0
let skinRequest = 0

async function updateHeadUrl(skin: Skin | null) {
	const request = ++headRequest
	equippedHeadUrl.value = undefined
	if (!skin) return
	const url = await renderSkinHead(skin)
	if (request === headRequest) equippedHeadUrl.value = url
}

onUnmounted(() => {
	headRequest++
	skinRequest++
})

const accountsInputModals = ref<AccountsInputModalsHandle | null>(null)
const accountsErrorModals = ref<AccountsErrorModalsHandle | null>(null)

const offlinePlayerName = ref('')
const { authenticate: addExternalProfile, disabled: externalAuthDisabled } =
	useExternalAuthentication({
		onAuthenticated: async (credentials) => {
			await setAccount(credentials)
			accountsInputModals.value?.hideAuth()
		},
		onError: (error) => {
			handleError(error)
			accountsErrorModals.value?.showUnexpectedError()
		},
	})

function getAccountType(account?: MinecraftCredential) {
	switch (account?.account_type) {
		case 'microsoft':
			return MicrosoftIcon
		case 'offline':
			return OfflineIcon
		default:
			return getExternalAuthProvider(account?.account_type)?.icon ?? null
	}
}

function showOfflineLoginModal() {
	accountsInputModals.value?.showOffline()
}

function showAccountLoginModal() {
	accountsInputModals.value?.showAuth()
}

function retryAddOfflineProfile() {
	accountsErrorModals.value?.hideInputOfflineError()
	offlineLoginDisabled.value = false
	clearOfflineFields()
	showOfflineLoginModal()
}

function clearOfflineFields() {
	offlinePlayerName.value = ''
}

async function addOfflineProfile() {
	if (offlineLoginDisabled.value) {
		return
	}

	offlineLoginDisabled.value = true

	const name = offlinePlayerName.value.trim()
	const isValidName =
		nameRegex.test(name) &&
		name.length >= minOfflinePlayerNameLength &&
		name.length <= maxOfflinePlayerNameLength

	if (!isValidName) {
		accountsInputModals.value?.hideOffline()
		accountsErrorModals.value?.showInputOfflineError()
		offlineLoginDisabled.value = false
		clearOfflineFields()
		return
	}

	try {
		const result = await offline_login(name)
		accountsInputModals.value?.hideOffline()

		if (result) {
			await setAccount(result)
			await refreshValues()
		} else {
			accountsErrorModals.value?.showUnexpectedError()
		}
	} catch (error) {
		handleError(error)
		accountsErrorModals.value?.showUnexpectedError()
	} finally {
		clearOfflineFields()
		window.setTimeout(() => {
			offlineLoginDisabled.value = false
		}, offlineLoginCooldownMs)
	}
}

async function refreshAccounts() {
	defaultUser.value = await get_default_user().catch(handleError)
	const userList = await users().catch(handleError)
	accounts.value = Array.isArray(userList) ? [...userList] : []
	accounts.value.sort((a, b) => (a.profile?.name ?? '').localeCompare(b.profile?.name ?? ''))
}

/** Fetching skins can wait on Mojang for a long time when offline, so the card never blocks on it. */
async function refreshEquippedSkin() {
	const request = ++skinRequest
	try {
		const skins = await get_available_skins()
		if (request !== skinRequest) return
		equippedSkin.value = skins.find((skin) => skin.is_equipped) ?? null

		await updateHeadUrl(equippedSkin.value)
	} catch {
		if (request !== skinRequest) return
		equippedSkin.value = null
		void updateHeadUrl(null)
	}
}

async function refreshValues() {
	await refreshAccounts()
	await refreshEquippedSkin()
}

async function setEquippedSkin(skin: Skin) {
	skinRequest++
	equippedSkin.value = skin

	try {
		await updateHeadUrl(skin)
	} catch (error) {
		console.warn('Failed to get head render for equipped skin:', error)
	}
}

function setLoginDisabled(value: boolean) {
	loginDisabled.value = value
}

defineExpose({
	refreshValues,
	setEquippedSkin,
	setLoginDisabled,
	showAccountLoginModal,
	login,
	loginDisabled,
})

await refreshAccounts()
void refreshEquippedSkin()

const selectedAccount = computed(() =>
	accounts.value.find((account) => account.profile.id === defaultUser.value),
)

const avatarUrl = computed(() => {
	if (equippedSkin.value?.texture_key) {
		const cachedUrl = equippedHeadUrl.value
		if (cachedUrl) {
			return cachedUrl
		}

		return `https://mc-heads.net/avatar/${equippedSkin.value.texture_key}/128`
	}

	if (selectedAccount.value?.profile?.id) {
		return `https://mc-heads.net/avatar/${selectedAccount.value.profile.id}/128`
	}

	return 'https://launcher-files.modrinth.com/assets/steve_head.png'
})

function getAccountAvatarUrl(account: MinecraftCredential) {
	if (
		account.profile.id === selectedAccount.value?.profile?.id &&
		equippedSkin.value?.texture_key
	) {
		const cachedUrl = equippedHeadUrl.value
		if (cachedUrl) {
			return cachedUrl
		}
	}

	return `https://mc-heads.net/avatar/${account.profile.id}/128`
}

async function setAccount(account: MinecraftCredential) {
	defaultUser.value = account.profile.id
	await set_default_user(account.profile.id).catch(handleError)
	await refreshValues()
	emit('change')
}

async function login() {
	loginDisabled.value = true
	const loggedIn = await login_flow().catch(handleSevereError)

	if (loggedIn) {
		await setAccount(loggedIn)
		accountsInputModals.value?.hideAuth()
	}

	loginDisabled.value = false
}

async function logout(id: string) {
	await remove_user(id).catch(handleError)
	await refreshValues()

	if (!selectedAccount.value && accounts.value.length > 0) {
		await setAccount(accounts.value[0])
	} else {
		emit('change')
	}
}

useAppEvent('process', async (e) => {
	if (e.event === 'launched') {
		await refreshValues()
	}
})

onMounted(() => {
	void loadExternalAuthProviders().catch(handleError)
})
const messages = defineMessages({
	notSignedIn: {
		id: 'minecraft-account.not-signed-in',
		defaultMessage: 'Not signed in',
	},
	addAccount: {
		id: 'minecraft-account.add-account',
		defaultMessage: 'Add account',
	},
	removeAccount: {
		id: 'minecraft-account.remove-account',
		defaultMessage: 'Remove account',
	},
	selectAccount: {
		id: 'minecraft-account.select-account',
		defaultMessage: 'Select account',
	},
	minecraftAccount: {
		id: 'minecraft-account.label',
		defaultMessage: 'Minecraft account',
	},
})
</script>

<style scoped lang="scss">
:deep(.account-select) {
	border: none;
	outline: none;
	transition: background-color 0.15s ease;

	&:focus-visible {
		outline: 2px solid var(--color-brand);
		outline-offset: -2px;
	}
}

.vector-icon {
	width: 0.875rem;
	height: 0.875rem;
}
</style>
