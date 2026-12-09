<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import DOMPurify from 'dompurify'
import { marked } from 'marked'
import hljs from 'highlight.js/lib/common'
import pdfWorkerUrl from 'pdfjs-dist/build/pdf.worker.min.mjs?url'
import {
  Activity, ArrowUp, Check, CheckCheck, ChevronDown, CircleHelp,
  Copy, Ellipsis, ExternalLink, FileText, History, Image as ImageIcon, Menu, MessageSquare, Moon, Paperclip, RefreshCw,
  Plus, Search, Settings2, Sparkles, Square, Sun, Trash2, X, Zap,
} from '@lucide/vue'

marked.setOptions({ gfm: true, breaks: true })

const markdownRenderer = new marked.Renderer()
markdownRenderer.code = ({ text, lang }) => {
  const requestedLanguage = String(lang || '').trim().split(/\s+/)[0].toLowerCase()
  const language = /^[\w+#.-]+$/.test(requestedLanguage) && hljs.getLanguage(requestedLanguage) ? requestedLanguage : ''
  const highlighted = language
    ? hljs.highlight(text, { language, ignoreIllegals: true })
    : hljs.highlightAuto(text)
  const label = language || highlighted.language || 'text'
  return `<pre class="code-block"><div class="code-toolbar"><span class="code-language-tag">${label}</span><button type="button" class="code-copy-button" aria-label="Salin kode" title="Salin kode">Salin kode</button></div><code class="hljs${language ? ` language-${language}` : ''}">${highlighted.value}</code></pre>`
}

const STORAGE_KEY = 'nexa-ai-chat-v1'
const SIDEBAR_LAYOUT_KEY = 'nexa-sidebar-layout-v1'
const DEFAULT_SIDEBAR_WIDTH = 260
const MIN_SIDEBAR_WIDTH = 220
const MAX_SIDEBAR_WIDTH = 420
const DEFAULT_MODEL = 'nvidia/nemotron-3-ultra-550b-a55b:free'
const ATTACHMENT_DB_NAME = 'nexa-ai-chat-attachments'
const ATTACHMENT_STORE_NAME = 'files'
const MAX_ATTACHMENTS_PER_MESSAGE = 4
const MAX_IMAGE_SIZE = 8 * 1024 * 1024
const MAX_PDF_SIZE = 10 * 1024 * 1024
const MAX_TEXT_FILE_SIZE = 2 * 1024 * 1024
const MAX_TOTAL_ATTACHMENT_SIZE = 20 * 1024 * 1024
const MAX_EXTRACTED_TEXT_LENGTH = 100000
const MAX_PDF_PAGES = 30
const imageMimeTypes = new Set(['image/jpeg', 'image/png', 'image/webp', 'image/gif'])
const textFileExtensions = new Set(['txt', 'md', 'csv', 'json', 'xml', 'yaml', 'yml', 'log', 'js', 'jsx', 'ts', 'tsx', 'py', 'html', 'css', 'sql', 'sh', 'go', 'rs', 'java', 'c', 'cpp', 'h', 'hpp'])
const fallbackModels = [
  { id: DEFAULT_MODEL, name: 'NVIDIA: Nemotron 3 Ultra (gratis)', contextLength: 1000000, isFree: true, isOpenWeight: true },
  { id: 'nvidia/nemotron-3.5-lightning:free', name: 'NVIDIA: Nemotron 3.5 Lightning (gratis)', contextLength: 1000000, isFree: true, isOpenWeight: true },
  { id: 'nvidia/nemotron-3.5-super-vl:free', name: 'NVIDIA: Nemotron 3.5 Super VL (gratis)', contextLength: 1000000, isFree: true, isOpenWeight: true, supportsVision: true },
  { id: 'nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free', name: 'NVIDIA: Nemotron 3 Nano Omni (gratis)', contextLength: 256000, isFree: true, isOpenWeight: true, supportsVision: true },
  { id: 'google/gemma-4-31b-it:free', name: 'Google: Gemma 4 31B (gratis)', contextLength: 262144, isFree: true, isOpenWeight: true, supportsVision: true },
  { id: 'google/gemma-4-26b-a4b-it:free', name: 'Google: Gemma 4 26B A4B (gratis)', contextLength: 262144, isFree: true, isOpenWeight: true, supportsVision: true },
  { id: 'particle-ai/particle-1:free', name: 'Particle AI: Particle-1 (gratis)', contextLength: 1048576, isFree: true, isOpenWeight: false, supportsVision: true },
  { id: 'openrouter/free', name: 'OpenRouter: Free Models Router', contextLength: 200000, isFree: true, isOpenWeight: false, supportsVision: true },
  { id: 'stealth/tinsel-alpha', name: 'Tinsel Alpha (gratis saat ini)', contextLength: 1048576, isFree: true, isOpenWeight: false, supportsVision: true },
  { id: '~recursive/flint-latest:free', name: 'Recursive: Flint Latest (gratis)', contextLength: 262144, isFree: true, isOpenWeight: false },
  { id: 'recursive/flint-v1.1:free', name: 'Recursive: Flint 1.1 (gratis)', contextLength: 262144, isFree: true, isOpenWeight: true },
  { id: 'liquid/lfm-3-1.7b:free', name: 'LiquidAI: LFM3-1.7B (gratis)', contextLength: 262144, isFree: true, isOpenWeight: true },
  { id: 'openai/gpt-oss-120b', name: 'OpenAI: GPT-OSS 120B', contextLength: 131072, isFree: false, isOpenWeight: true },
  { id: 'openai/gpt-6.2-sol', name: 'OpenAI: GPT-6.2 Sol', contextLength: 1050000, isFree: false, isOpenWeight: false },
  { id: 'anthropic/claude-sonnet-5.5', name: 'Anthropic: Claude Sonnet 5.5', contextLength: 1000000, isFree: false, isOpenWeight: false },
  { id: 'anthropic/claude-opus-5.5', name: 'Anthropic: Claude Opus 5.5', contextLength: 1000000, isFree: false, isOpenWeight: false },
  { id: 'anthropic/claude-haiku-5.5', name: 'Anthropic: Claude Haiku 5.5', contextLength: 1000000, isFree: false, isOpenWeight: false },
  { id: 'qwen/qwen3-coder', name: 'Qwen: Qwen3 Coder 480B A35B', contextLength: 262144, isFree: false, isOpenWeight: true, supportsCoding: true, license: 'Apache 2.0' },
  { id: 'qwen/qwen3-coder-next', name: 'Qwen: Qwen3 Coder Next', contextLength: 262144, isFree: false, isOpenWeight: true, supportsCoding: true, license: 'Apache 2.0' },
  { id: 'qwen/qwen3-coder-30b-a3b-instruct', name: 'Qwen: Qwen3 Coder 30B A3B Instruct', contextLength: 262144, isFree: false, isOpenWeight: true, supportsCoding: true, license: 'Apache 2.0' },
  { id: 'qwen/qwen4-max', name: 'Qwen: Qwen4 Max', contextLength: 1000000, isFree: false, isOpenWeight: false },
  { id: 'qwen/qwen4-35b-a3b', name: 'Qwen: Qwen4 35B A3B', contextLength: 1048576, isFree: false, isOpenWeight: true },
  { id: 'deepseek/deepseek-v4-pro', name: 'DeepSeek: V4 Pro', contextLength: 1048576, isFree: false, isOpenWeight: true },
  { id: 'deepseek/deepseek-v4.1-flash', name: 'DeepSeek: V4.1 Flash', contextLength: 1048576, isFree: false, isOpenWeight: true },
  { id: 'deepseek/deepseek-r1-0528', name: 'DeepSeek: R1 0528', contextLength: 163840, isFree: false, isOpenWeight: true },
  { id: 'meta-llama/llama-3.3-70b-instruct', name: 'Meta: Llama 3.3 70B Instruct', contextLength: 131072, isFree: false, isOpenWeight: true },
]
const groqModels = [
  { id: 'openai/gpt-oss-120b', name: 'OpenAI: GPT-OSS 120B', contextLength: 131072, isOpenWeight: true, isFree: true },
  { id: 'openai/gpt-oss-20b', name: 'OpenAI: GPT-OSS 20B', contextLength: 131072, isOpenWeight: true, isFree: true },
  { id: 'qwen/qwen3.8-27b', name: 'Qwen: Qwen 3.8 27B', contextLength: 131072, isOpenWeight: true, supportsVision: true, isFree: true },
  { id: 'llama-3.3-70b-versatile', name: 'Meta: Llama 3.3 70B Versatile', contextLength: 131072, isOpenWeight: true, isFree: true },
  { id: 'llama-3.1-8b-instant', name: 'Meta: Llama 3.1 8B Instant', contextLength: 131072, isOpenWeight: true, isFree: true },
]
const modelScopeModels = [
  { id: 'Qwen/Qwen3.5-35B-A3B', name: 'Qwen 3.5 35B A3B', isFree: true },
  { id: 'Qwen/Qwen2.5-Coder-32B-Instruct', name: 'Qwen 2.5 Coder 32B Instruct', supportsCoding: true, isFree: true },
]
const huggingFaceModels = [
  { id: 'zai-org/GLM-4.5V', name: 'Z.ai: GLM-4.5V', isOpenWeight: true, supportsVision: true },
  { id: 'deepseek-ai/DeepSeek-V3-0324', name: 'DeepSeek: V3 0324', isOpenWeight: true },
  { id: 'Qwen/Qwen3-Coder-480B-A35B-Instruct', name: 'Qwen: 3 Coder 480B A35B', isOpenWeight: true, supportsCoding: true },
]
const cerebrasModels = [
  { id: 'gpt-oss-120b', name: 'OpenAI: GPT-OSS 120B', isOpenWeight: true },
  { id: 'qwen-3.8-27b', name: 'Qwen: Qwen 3.8 27B', isOpenWeight: true },
]
const nvidiaModels = [
  { id: 'meta/llama-3.3-70b-instruct', name: 'Meta: Llama 3.3 70B Instruct', isOpenWeight: true, isFree: true },
  { id: 'microsoft/phi-4-mini-instruct', name: 'Microsoft: Phi 4 Mini Instruct', isOpenWeight: true, isFree: true },
  { id: 'deepseek-ai/deepseek-v4-flash', name: 'DeepSeek: V4 Flash', isOpenWeight: true, isFree: true },
]
const providerPresets = {
  openrouter: { name: 'OpenRouter', description: 'Banyak model, satu API', baseUrl: 'https://openrouter.ai/api/v1', model: DEFAULT_MODEL, keyRequired: true },
  groq: { name: 'Groq', description: 'Inferensi cepat', baseUrl: 'https://api.groq.com/openai/v1', model: 'openai/gpt-oss-120b', keyRequired: true },
  modelscope: { name: 'ModelScope', description: 'Open-source API-Inference', baseUrl: 'https://api-inference.modelscope.ai/v1', model: 'Qwen/Qwen3.5-35B-A3B', keyRequired: true, supportsModelList: false },
  huggingface: { name: 'Hugging Face', description: 'Router model open-source', baseUrl: 'https://router.huggingface.co/v1', model: 'zai-org/GLM-4.5V', keyRequired: true, supportsModelList: false },
  cerebras: { name: 'Cerebras', description: 'Inferensi open-weight cepat', baseUrl: 'https://api.cerebras.ai/v1', model: 'qwen-3.8-27b', keyRequired: true },
  nvidia: { name: 'NVIDIA NIM', description: 'Katalog model open-weight', baseUrl: 'https://integrate.api.nvidia.com/v1', model: 'meta/llama-3.3-70b-instruct', keyRequired: true, supportsModelList: false },
  ollama: { name: 'Ollama lokal', description: 'Berjalan di perangkatmu', baseUrl: 'http://localhost:11434/v1', model: 'llama3.2', keyRequired: false },
  custom: { name: 'Endpoint kustom', description: 'Provider lainnya', baseUrl: '', model: '', keyRequired: false },
}
const providerModelCatalogs = {
  groq: {
    title: 'Model chat Groq',
    searchPlaceholder: 'Cari GPT-OSS, Qwen, atau Llama...',
    tag: 'Gratis · Groq',
    note: 'Model gratis mengikuti batas rate limit/kuota akun Groq. Harga dan kebijakan akun dapat berubah.',
    models: groqModels,
  },
  modelscope: {
    title: 'Contoh model ModelScope',
    searchPlaceholder: 'Cari model ModelScope...',
    tag: 'Gratis · API-Inference',
    note: 'Kuota inference komunitas dan akses akun berlaku. Periksa dukungan API-Inference serta syarat akun ModelScope.',
    models: modelScopeModels,
  },
  huggingface: {
    title: 'Contoh model Hugging Face',
    searchPlaceholder: 'Cari GLM, DeepSeek, atau Qwen...',
    tag: 'Inference',
    note: 'Inference Providers Hugging Face mengenakan biaya/kuota per akun; model tanpa harga gratis terkonfirmasi disembunyikan.',
    models: huggingFaceModels,
  },
  cerebras: {
    title: 'Model shared inference Cerebras',
    searchPlaceholder: 'Cari GPT-OSS atau Qwen...',
    tag: 'Shared inference',
    note: 'Tidak ada model gratis permanen yang terkonfirmasi di katalog ini; model tanpa harga $0 disembunyikan.',
    models: cerebrasModels,
  },
  nvidia: {
    title: 'Contoh model NVIDIA NIM',
    searchPlaceholder: 'Cari Llama, Phi, atau DeepSeek...',
    tag: 'Gratis · NIM',
    note: 'Endpoint gratis NVIDIA dapat memiliki rate limit/kuota; ketersediaan dan kebijakan akun dapat berubah.',
    models: nvidiaModels,
  },
}
const providerGuides = {
  openrouter: { url: 'https://openrouter.ai/settings/keys', label: 'Buat API key OpenRouter' },
  groq: { url: 'https://console.groq.com/keys', label: 'Buat API key Groq' },
  modelscope: { url: 'https://modelscope.ai/my/myaccesstoken', label: 'Ambil token ModelScope' },
  huggingface: { url: 'https://huggingface.co/settings/tokens', label: 'Buat token Hugging Face' },
  cerebras: { url: 'https://cloud.cerebras.ai/platform/', label: 'Buat API key Cerebras' },
  nvidia: { url: 'https://build.nvidia.com/', label: 'Buka katalog NVIDIA NIM' },
  ollama: { url: 'https://ollama.com/download', label: 'Unduh Ollama (tanpa API key)' },
}
const usageProviderCards = [
  { id: 'openrouter', name: 'OpenRouter', description: 'Usage dan batas key tersedia melalui API resmi.', url: 'https://openrouter.ai/activity', urlLabel: 'Buka aktivitas OpenRouter' },
  { id: 'groq', name: 'Groq', description: 'Usage dan rate limit tersedia di dashboard Groq.', url: 'https://console.groq.com/settings/limits', urlLabel: 'Buka Limits Groq' },
  { id: 'modelscope', name: 'ModelScope', description: 'Periksa usage dan kuota di dashboard akun ModelScope.', url: 'https://modelscope.ai/my/myaccesstoken', urlLabel: 'Buka akun ModelScope' },
  { id: 'huggingface', name: 'Hugging Face', description: 'Usage dan kredit inference dikelola di billing Hugging Face.', url: 'https://huggingface.co/settings/billing', urlLabel: 'Buka billing Hugging Face' },
  { id: 'cerebras', name: 'Cerebras', description: 'Periksa pemakaian dan kredit di dashboard Cerebras.', url: 'https://cloud.cerebras.ai/platform/', urlLabel: 'Buka dashboard Cerebras' },
  { id: 'nvidia', name: 'NVIDIA NIM', description: 'Kuota dan pemakaian tersedia melalui akun NVIDIA.', url: 'https://build.nvidia.com/', urlLabel: 'Buka dashboard NVIDIA' },
  { id: 'ollama', name: 'Ollama lokal', description: 'Tidak memakai API key atau kuota provider; penggunaan berjalan di perangkat ini.' },
  { id: 'custom', name: 'Endpoint kustom', description: 'Usage bergantung pada dashboard provider endpoint kustom.' },
]
const modelScopeAccountUrl = 'https://modelscope.ai/my/settings/account'
let attachmentDatabasePromise = null

function openAttachmentDatabase() {
  if (!('indexedDB' in window)) throw new Error('Browser ini tidak mendukung penyimpanan lampiran lokal.')
  if (!attachmentDatabasePromise) {
    attachmentDatabasePromise = new Promise((resolve, reject) => {
      const request = window.indexedDB.open(ATTACHMENT_DB_NAME, 1)
      request.onupgradeneeded = () => request.result.createObjectStore(ATTACHMENT_STORE_NAME)
      request.onsuccess = () => resolve(request.result)
      request.onerror = () => reject(request.error || new Error('Penyimpanan lampiran tidak dapat dibuka.'))
      request.onblocked = () => reject(new Error('Penyimpanan lampiran sedang digunakan oleh tab lain. Muat ulang tab tersebut.'))
    })
  }
  return attachmentDatabasePromise
}

async function storeAttachment(id, record) {
  const database = await openAttachmentDatabase()
  return new Promise((resolve, reject) => {
    const transaction = database.transaction(ATTACHMENT_STORE_NAME, 'readwrite')
    transaction.objectStore(ATTACHMENT_STORE_NAME).put(record, id)
    transaction.oncomplete = () => resolve()
    transaction.onerror = () => reject(transaction.error || new Error('File lampiran gagal disimpan.'))
    transaction.onabort = () => reject(transaction.error || new Error('Penyimpanan file lampiran dibatalkan.'))
  })
}

async function readAttachment(id) {
  const database = await openAttachmentDatabase()
  return new Promise((resolve, reject) => {
    const transaction = database.transaction(ATTACHMENT_STORE_NAME, 'readonly')
    const request = transaction.objectStore(ATTACHMENT_STORE_NAME).get(id)
    request.onsuccess = () => resolve(request.result || null)
    request.onerror = () => reject(request.error || new Error('File lampiran tidak dapat dibaca.'))
    transaction.onabort = () => reject(transaction.error || new Error('Pembacaan file lampiran dibatalkan.'))
  })
}

async function deleteAttachments(ids) {
  if (!ids.length) return
  const database = await openAttachmentDatabase()
  return new Promise((resolve, reject) => {
    const transaction = database.transaction(ATTACHMENT_STORE_NAME, 'readwrite')
    const store = transaction.objectStore(ATTACHMENT_STORE_NAME)
    ids.forEach(id => store.delete(id))
    transaction.oncomplete = () => resolve()
    transaction.onerror = () => reject(transaction.error || new Error('File lampiran gagal dihapus.'))
    transaction.onabort = () => reject(transaction.error || new Error('Penghapusan file lampiran dibatalkan.'))
  })
}

async function extractPdfText(file) {
  const pdfjsLib = await import('pdfjs-dist')
  pdfjsLib.GlobalWorkerOptions.workerSrc = pdfWorkerUrl
  const pdf = await pdfjsLib.getDocument({ data: await file.arrayBuffer() }).promise
  try {
    if (pdf.numPages > MAX_PDF_PAGES) throw new Error(`PDF dibatasi hingga ${MAX_PDF_PAGES} halaman.`)
    const pages = []
    for (let pageNumber = 1; pageNumber <= pdf.numPages; pageNumber += 1) {
      const page = await pdf.getPage(pageNumber)
      const content = await page.getTextContent()
      pages.push(content.items.map(item => item.str || '').join(' '))
    }
    const text = pages.join('\n').trim()
    if (!text) throw new Error('PDF ini tidak memiliki teks yang dapat dibaca. PDF hasil scan perlu diubah menjadi teks atau dikirim sebagai gambar.')
    return { textContent: text.slice(0, MAX_EXTRACTED_TEXT_LENGTH), truncated: text.length > MAX_EXTRACTED_TEXT_LENGTH }
  } finally {
    await pdf.destroy()
  }
}

function fileToDataUrl(file) {
  return new Promise((resolve, reject) => {
    const reader = new FileReader()
    reader.onload = () => typeof reader.result === 'string' ? resolve(reader.result) : reject(new Error('Gambar tidak dapat dibaca.'))
    reader.onerror = () => reject(reader.error || new Error('Gambar tidak dapat dibaca.'))
    reader.readAsDataURL(file)
  })
}

function freshSettings() {
  return { provider: 'openrouter', baseUrl: providerPresets.openrouter.baseUrl, model: providerPresets.openrouter.model, apiKey: '', apiKeys: {}, systemPrompt: 'Kamu adalah asisten AI yang membantu, jelas, dan ramah. Jawab dalam bahasa yang digunakan pengguna.', temperature: 0.7 }
}

function loadState() {
  try {
    const saved = JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}')
    const storedSettings = saved.settings || {}
    const savedSettings = { ...freshSettings(), ...storedSettings }
    const provider = Object.prototype.hasOwnProperty.call(providerPresets, savedSettings.provider) ? savedSettings.provider : 'custom'
    const storedApiKeys = storedSettings.apiKeys
    const hasStoredApiKeys = storedApiKeys && typeof storedApiKeys === 'object' && !Array.isArray(storedApiKeys)
    const apiKeys = Object.fromEntries(Object.keys(providerPresets).map(keyProvider => [
      keyProvider,
      typeof storedApiKeys?.[keyProvider] === 'string' ? storedApiKeys[keyProvider] : '',
    ]))
    if (!hasStoredApiKeys && typeof storedSettings.apiKey === 'string') apiKeys[provider] = storedSettings.apiKey
    savedSettings.provider = provider
    savedSettings.apiKeys = apiKeys
    savedSettings.apiKey = apiKeys[provider]
    if (savedSettings.model === 'openai/gpt-oss-20b:free') savedSettings.model = DEFAULT_MODEL
    return {
      chats: Array.isArray(saved.chats) ? saved.chats : [],
      activeChatId: saved.activeChatId || null,
      settings: savedSettings,
      theme: saved.theme === 'dark' ? 'dark' : 'light',
    }
  } catch {
    return { chats: [], activeChatId: null, settings: freshSettings(), theme: 'light' }
  }
}

function loadSidebarLayout() {
  try {
    const saved = JSON.parse(localStorage.getItem(SIDEBAR_LAYOUT_KEY) || '{}')
    const width = Number(saved.width)
    return {
      width: Number.isFinite(width) ? Math.min(MAX_SIDEBAR_WIDTH, Math.max(MIN_SIDEBAR_WIDTH, width)) : DEFAULT_SIDEBAR_WIDTH,
      collapsed: saved.collapsed === true,
    }
  } catch {
    return { width: DEFAULT_SIDEBAR_WIDTH, collapsed: false }
  }
}

const initial = loadState()
const initialSidebarLayout = loadSidebarLayout()
const chats = ref(initial.chats)
const activeChatId = ref(initial.activeChatId)
const settings = ref(initial.settings)
const theme = ref(initial.theme)
const sidebarWidth = ref(initialSidebarLayout.width)
const isSidebarCollapsed = ref(initialSidebarLayout.collapsed)
const isSidebarResizing = ref(false)
const sidebarCssWidth = computed(() => `${isSidebarCollapsed.value ? 76 : sidebarWidth.value}px`)
const activeChat = computed(() => chats.value.find(chat => chat.id === activeChatId.value) || null)
const messages = computed(() => activeChat.value?.messages || [])
const input = ref('')
const pendingAttachments = ref([])
const attachmentInput = ref(null)
const attachmentNotice = ref('')
const isDragOverComposer = ref(false)
const searchQuery = ref('')
const isSearching = ref(false)
const activeView = ref('chat')
const isModelPickerOpen = ref(false)
const isProfileMenuOpen = ref(false)
const isMobileSidebarOpen = ref(false)
const isGenerating = ref(false)
const errorMessage = ref('')
const modelScopeBindingRequired = ref(false)
const failedRequest = ref(null)
const visionModelSelectionSuggested = ref(false)
const connectionMessage = ref('')
const connectionState = ref('idle')
const modelCatalog = ref(fallbackModels)
const modelSearch = ref('')
const modelDraft = ref(settings.value.model)
const catalogLoading = ref(false)
const catalogLoaded = ref(false)
const catalogError = ref('')
const openRouterUsage = ref(null)
const usageLoading = ref(false)
const usageError = ref('')
const usageLastUpdated = ref(null)
const apiKeyVisible = ref(false)
const copiedMessageId = ref(null)
const copiedCodeNotice = ref(false)
const inputElement = ref(null)
const conversationElement = ref(null)
const providerSettingsElement = ref(null)
const profileMenuElement = ref(null)
const searchElement = ref(null)
let controller = null
let copyTimer = null
let copiedCodeTimer = null
let composerDragDepth = 0
let attachmentQueue = Promise.resolve()

const filteredChats = computed(() => {
  const sorted = [...chats.value].sort((a, b) => b.updatedAt - a.updatedAt)
  const query = searchQuery.value.trim().toLowerCase()
  return query ? sorted.filter(chat => chat.title.toLowerCase().includes(query) || chat.messages.some(message => message.content.toLowerCase().includes(query))) : sorted
})

const chatGroups = computed(() => {
  const now = new Date()
  const startToday = new Date(now.getFullYear(), now.getMonth(), now.getDate()).getTime()
  const yesterday = startToday - 86400000
  const weekAgo = startToday - 7 * 86400000
  const groups = [
    { title: 'Hari ini', chats: [] },
    { title: 'Kemarin', chats: [] },
    { title: '7 hari terakhir', chats: [] },
    { title: 'Sebelumnya', chats: [] },
  ]
  for (const chat of filteredChats.value) {
    const date = chat.updatedAt || chat.createdAt
    if (date >= startToday) groups[0].chats.push(chat)
    else if (date >= yesterday) groups[1].chats.push(chat)
    else if (date >= weekAgo) groups[2].chats.push(chat)
    else groups[3].chats.push(chat)
  }
  return groups.filter(group => group.chats.length)
})

const providerLabel = computed(() => providerPresets[settings.value.provider]?.name || 'Endpoint kustom')
const canRetryFailedMessage = computed(() => failedRequest.value?.chatId === activeChatId.value)
const selectedModelSupportsVision = computed(() => {
  const models = settings.value.provider === 'openrouter'
    ? modelCatalog.value
    : providerModelCatalogs[settings.value.provider]?.models || []
  const model = models.find(item => item.id === settings.value.model)
  return model ? model.supportsVision === true : null
})
const usageProviders = computed(() => usageProviderCards.map(provider => ({
  ...provider,
  hasKey: Boolean(settings.value.apiKeys?.[provider.id]?.trim()),
})))
const hasOpenRouterApiKey = computed(() => Boolean(
  settings.value.apiKeys?.openrouter?.trim()
  || (settings.value.provider === 'openrouter' && settings.value.apiKey?.trim()),
))
const openRouterLimitProgress = computed(() => {
  if (openRouterUsage.value?.limit == null || openRouterUsage.value?.limit_remaining == null) return null
  const limit = Number(openRouterUsage.value?.limit)
  const remaining = Number(openRouterUsage.value?.limit_remaining)
  if (!Number.isFinite(limit) || !Number.isFinite(remaining) || limit <= 0) return null
  return Math.min(100, Math.max(0, ((limit - remaining) / limit) * 100))
})
const providerNote = computed(() => {
  if (settingsDraft.value.provider === 'openrouter') return 'Satu API key OpenRouter dapat digunakan untuk semua model di katalog. Model gratis tetap memiliki batas penggunaan provider.'
  if (settingsDraft.value.provider === 'groq') return 'Buat API key di Groq Console, lalu tempel di sini. Ketersediaan model dan batas gratis mengikuti Groq.'
  if (settingsDraft.value.provider === 'modelscope') return 'Gunakan token akses ModelScope. Hanya model dengan dukungan API-Inference yang dapat dipanggil; akses akun dapat memerlukan verifikasi dan batas penggunaan berlaku.'
  if (settingsDraft.value.provider === 'huggingface') return 'Gunakan token Hugging Face. Model harus memiliki provider inference yang tersedia; kuota gratis dapat berubah dan tidak dijamin.'
  if (settingsDraft.value.provider === 'cerebras') return 'Gunakan API key Cerebras. Free Trial Shared Inference memiliki batas pemakaian dan model yang tersedia dapat berubah.'
  if (settingsDraft.value.provider === 'nvidia') return 'Gunakan API key NVIDIA NIM. Periksa katalog dan kebijakan kuota/biaya terbaru sebelum memilih model.'
  if (settingsDraft.value.provider === 'ollama') return 'Install dan jalankan Ollama di komputer ini, lalu unduh model. Tidak perlu akun atau API key; server lokal harus mengizinkan koneksi browser (CORS).'
  return 'Gunakan API key dari penyedia endpoint ini jika diperlukan. Pastikan server mendukung OpenAI Chat Completions dan CORS.'
})
const isConfigured = computed(() => Boolean(settings.value.baseUrl && settings.value.model && (!providerPresets[settings.value.provider]?.keyRequired || settings.value.apiKey.trim())))
const filteredModels = computed(() => {
  const query = modelSearch.value.trim().toLowerCase()
  return modelCatalog.value
    .filter(model => model.isFree === true && (!query || `${model.name} ${model.id} ${model.description || ''} ${model.supportsCoding ? 'coding code programmer' : ''} ${model.supportsVision ? 'vision image' : ''}`.toLowerCase().includes(query)))
    .sort((a, b) => b.contextLength - a.contextLength || a.name.localeCompare(b.name))
})
const providerModelCatalog = computed(() => providerModelCatalogs[settings.value.provider] || null)
const filteredProviderModels = computed(() => {
  const query = modelSearch.value.trim().toLowerCase()
  const models = providerModelCatalog.value?.models || []
  return models.filter(model => model.isFree === true && `${model.name} ${model.id} ${model.supportsCoding ? 'coding code programmer' : ''} ${model.supportsVision ? 'vision image' : ''}`.toLowerCase().includes(query))
})

watch([chats, activeChatId, settings, theme], () => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify({ chats: chats.value, activeChatId: activeChatId.value, settings: settings.value, theme: theme.value }))
}, { deep: true })

watch(messages, async () => {
  await nextTick()
  scrollToBottom(isGenerating.value)
}, { deep: true })

function scrollToBottom(smooth = false) {
  const conversation = conversationElement.value
  if (!conversation) return
  const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  conversation.scrollTo({
    top: conversation.scrollHeight,
    behavior: smooth && !reduceMotion ? 'smooth' : 'auto',
  })
}

function focusComposer() {
  nextTick(() => inputElement.value?.focus())
}

function saveSidebarLayout() {
  localStorage.setItem(SIDEBAR_LAYOUT_KEY, JSON.stringify({ width: sidebarWidth.value, collapsed: isSidebarCollapsed.value }))
}

function toggleSidebar() {
  isSidebarCollapsed.value = !isSidebarCollapsed.value
  saveSidebarLayout()
}

function toggleSearch() {
  isSearching.value = !isSearching.value
  searchQuery.value = ''
  if (isSearching.value && isSidebarCollapsed.value) {
    isSidebarCollapsed.value = false
    saveSidebarLayout()
  }
  if (isSearching.value) nextTick(() => searchElement.value?.focus())
}

function startSidebarResize(event) {
  if (isSidebarCollapsed.value || event.button !== 0) return
  isSidebarResizing.value = true
  event.currentTarget.setPointerCapture(event.pointerId)
}

function resizeSidebar(event) {
  if (!isSidebarResizing.value) return
  sidebarWidth.value = Math.min(MAX_SIDEBAR_WIDTH, Math.max(MIN_SIDEBAR_WIDTH, event.clientX))
}

function stopSidebarResize(event) {
  if (!isSidebarResizing.value) return
  isSidebarResizing.value = false
  if (event.currentTarget.hasPointerCapture(event.pointerId)) event.currentTarget.releasePointerCapture(event.pointerId)
  saveSidebarLayout()
}

function adjustSidebarWidth(delta) {
  if (isSidebarCollapsed.value) return
  sidebarWidth.value = Math.min(MAX_SIDEBAR_WIDTH, Math.max(MIN_SIDEBAR_WIDTH, sidebarWidth.value + delta))
  saveSidebarLayout()
}

function newChat() {
  if (isGenerating.value) stopGeneration()
  discardPendingAttachments()
  activeView.value = 'chat'
  activeChatId.value = null
  input.value = ''
  errorMessage.value = ''
  failedRequest.value = null
  isMobileSidebarOpen.value = false
  focusComposer()
}

function selectChat(chatId) {
  discardPendingAttachments()
  activeView.value = 'chat'
  activeChatId.value = chatId
  errorMessage.value = ''
  failedRequest.value = null
  isMobileSidebarOpen.value = false
}

async function removeChat(chatId) {
  const chat = chats.value.find(item => item.id === chatId)
  if (!chat) return
  const attachmentIds = chat.messages.flatMap(message => message.attachments?.map(attachment => attachment.id) || [])
  try {
    await deleteAttachments(attachmentIds)
  } catch (error) {
    attachmentNotice.value = `Lampiran percakapan tidak dapat dihapus: ${error.message || 'kesalahan penyimpanan lokal'}.`
    return
  }
  chats.value = chats.value.filter(chat => chat.id !== chatId)
  if (activeChatId.value === chatId) {
    activeChatId.value = null
    errorMessage.value = ''
  }
}

function makeTitle(text) {
  const words = text.trim().split(/\s+/)
  return words.length > 8 ? `${words.slice(0, 8).join(' ')}…` : text.trim()
}

function renderMarkdown(content) {
  return DOMPurify.sanitize(marked.parse(content || '', { renderer: markdownRenderer }))
}

function formatTime(timestamp) {
  return new Intl.DateTimeFormat('id-ID', { hour: '2-digit', minute: '2-digit' }).format(timestamp)
}

function classifyAttachment(file) {
  const extension = file.name.split('.').pop()?.toLowerCase() || ''
  const imageTypesByExtension = { jpg: 'image/jpeg', jpeg: 'image/jpeg', png: 'image/png', webp: 'image/webp', gif: 'image/gif' }
  const imageType = file.type || imageTypesByExtension[extension]
  if (imageMimeTypes.has(imageType)) return { kind: 'image', type: imageType }
  if (extension === 'pdf' || file.type === 'application/pdf') return { kind: 'pdf', type: 'application/pdf' }
  if (file.type.startsWith('text/') || ['application/json', 'application/xml'].includes(file.type) || textFileExtensions.has(extension)) {
    return { kind: 'text', type: file.type || 'text/plain' }
  }
  return null
}

function formatAttachmentSize(size) {
  if (size < 1024) return `${size} B`
  return size < 1024 * 1024 ? `${Math.round(size / 1024)} KB` : `${(size / (1024 * 1024)).toFixed(1)} MB`
}

async function addAttachmentFiles(files) {
  attachmentNotice.value = ''

  for (const file of files) {
    if (pendingAttachments.value.length >= MAX_ATTACHMENTS_PER_MESSAGE) {
      attachmentNotice.value = `Maksimal ${MAX_ATTACHMENTS_PER_MESSAGE} lampiran per pesan.`
      break
    }

    const attachmentType = classifyAttachment(file)
    if (!attachmentType) {
      attachmentNotice.value = `"${file.name}" tidak didukung. Pilih gambar, PDF, atau file teks/kode.`
      continue
    }

    const maxSize = attachmentType.kind === 'image' ? MAX_IMAGE_SIZE : attachmentType.kind === 'pdf' ? MAX_PDF_SIZE : MAX_TEXT_FILE_SIZE
    if (file.size > maxSize) {
      attachmentNotice.value = `"${file.name}" terlalu besar. Batasnya ${formatAttachmentSize(maxSize)}.`
      continue
    }

    const pendingSize = pendingAttachments.value.reduce((total, item) => total + item.size, 0)
    if (pendingSize + file.size > MAX_TOTAL_ATTACHMENT_SIZE) {
      attachmentNotice.value = `Total lampiran per pesan dibatasi ${formatAttachmentSize(MAX_TOTAL_ATTACHMENT_SIZE)}.`
      break
    }

    try {
      let record = { blob: file }
      if (attachmentType.kind === 'pdf') record = { blob: file, ...await extractPdfText(file) }
      else if (attachmentType.kind === 'text') {
        const text = await file.text()
        record = { blob: file, textContent: text.slice(0, MAX_EXTRACTED_TEXT_LENGTH), truncated: text.length > MAX_EXTRACTED_TEXT_LENGTH }
      }

      const id = crypto.randomUUID()
      await storeAttachment(id, record)
      pendingAttachments.value.push({
        id,
        name: file.name,
        type: attachmentType.type,
        kind: attachmentType.kind,
        size: file.size,
        previewUrl: attachmentType.kind === 'image' ? URL.createObjectURL(file) : '',
      })
    } catch (error) {
      attachmentNotice.value = `File "${file.name}" gagal diproses: ${error.message || 'kesalahan tidak diketahui'}.`
    }
  }
}

function queueAttachmentFiles(files) {
  attachmentQueue = attachmentQueue.then(() => addAttachmentFiles(files)).catch(error => {
    attachmentNotice.value = `Lampiran gagal diproses: ${error.message || 'kesalahan tidak diketahui'}.`
  })
  return attachmentQueue
}

async function handleAttachmentSelection(event) {
  const files = Array.from(event.target.files || [])
  event.target.value = ''
  await queueAttachmentFiles(files)
}

function clipboardFiles(event) {
  const items = Array.from(event.clipboardData?.items || [])
  const itemFiles = items
    .filter(item => item.kind === 'file')
    .map(item => item.getAsFile())
    .filter(Boolean)
  const files = itemFiles.length ? itemFiles : Array.from(event.clipboardData?.files || [])
  return files.map((file, index) => {
    if (file.name) return file
    const extension = { 'image/jpeg': 'jpg', 'image/png': 'png', 'image/webp': 'webp', 'image/gif': 'gif', 'application/pdf': 'pdf', 'application/json': 'json', 'application/xml': 'xml' }[file.type]
      || (file.type.startsWith('text/') ? 'txt' : 'bin')
    return new File([file], `clipboard-${Date.now()}-${index + 1}.${extension}`, { type: file.type || 'application/octet-stream' })
  })
}

function handleComposerPaste(event) {
  const files = clipboardFiles(event)
  if (!files.length) return
  event.preventDefault()
  queueAttachmentFiles(files)
}

function hasDraggedFiles(event) {
  return Array.from(event.dataTransfer?.types || []).includes('Files') || Boolean(event.dataTransfer?.files?.length)
}

function handleComposerDragEnter(event) {
  if (!hasDraggedFiles(event)) return
  event.preventDefault()
  composerDragDepth += 1
  isDragOverComposer.value = true
}

function handleComposerDragOver(event) {
  if (!hasDraggedFiles(event)) return
  event.preventDefault()
  if (event.dataTransfer) event.dataTransfer.dropEffect = 'copy'
}

function handleComposerDragLeave(event) {
  if (!hasDraggedFiles(event)) return
  event.preventDefault()
  composerDragDepth = Math.max(0, composerDragDepth - 1)
  if (!composerDragDepth) isDragOverComposer.value = false
}

function handleComposerDrop(event) {
  if (!hasDraggedFiles(event)) return
  event.preventDefault()
  composerDragDepth = 0
  isDragOverComposer.value = false
  queueAttachmentFiles(Array.from(event.dataTransfer?.files || []))
}

async function removePendingAttachment(attachment) {
  try {
    await deleteAttachments([attachment.id])
    if (attachment.previewUrl) URL.revokeObjectURL(attachment.previewUrl)
    pendingAttachments.value = pendingAttachments.value.filter(item => item.id !== attachment.id)
    attachmentNotice.value = ''
  } catch (error) {
    attachmentNotice.value = `Lampiran tidak dapat dihapus: ${error.message || 'kesalahan penyimpanan lokal'}.`
  }
}

function clearPendingAttachments() {
  pendingAttachments.value.forEach(attachment => {
    if (attachment.previewUrl) URL.revokeObjectURL(attachment.previewUrl)
  })
  pendingAttachments.value = []
}

async function discardPendingAttachments() {
  const attachments = [...pendingAttachments.value]
  if (!attachments.length) return
  try {
    await deleteAttachments(attachments.map(attachment => attachment.id))
    const discardedIds = new Set(attachments.map(attachment => attachment.id))
    attachments.forEach(attachment => {
      if (attachment.previewUrl) URL.revokeObjectURL(attachment.previewUrl)
    })
    pendingAttachments.value = pendingAttachments.value.filter(attachment => !discardedIds.has(attachment.id))
    if (!pendingAttachments.value.length) attachmentNotice.value = ''
  } catch (error) {
    attachmentNotice.value = `Lampiran tertunda tidak dapat dihapus: ${error.message || 'kesalahan penyimpanan lokal'}.`
  }
}

async function serializeMessageForApi(message) {
  if (!message.attachments?.length) return { role: message.role, content: message.content }

  const textParts = message.content.trim() ? [message.content.trim()] : []
  const imageParts = []
  for (const attachment of message.attachments) {
    const record = await readAttachment(attachment.id)
    if (!record) throw new Error(`Lampiran "${attachment.name}" tidak ditemukan di penyimpanan lokal. Lampirkan ulang file tersebut.`)
    if (attachment.kind === 'image') {
      imageParts.push({ type: 'image_url', image_url: { url: await fileToDataUrl(record.blob) } })
    } else {
      const suffix = record.truncated ? '\n[Konten dipotong pada batas ekstraksi 100.000 karakter.]' : ''
      textParts.push(`[Konten lampiran: ${attachment.name}]\n${record.textContent}${suffix}`)
    }
  }

  const content = textParts.join('\n\n')
  return {
    role: message.role,
    content: imageParts.length
      ? [...(content ? [{ type: 'text', text: content }] : []), ...imageParts]
      : content,
  }
}

async function copyCodeBlock(event) {
  const target = event.target
  if (!(target instanceof Element)) return
  const button = target.closest('.code-copy-button')
  if (!button) return
  const code = button.closest('pre')?.querySelector('code')?.textContent
  if (code === undefined || code === null) return

  try {
    await navigator.clipboard.writeText(code)
    button.textContent = 'Tersalin'
    copiedCodeNotice.value = true
    clearTimeout(copiedCodeTimer)
    copiedCodeTimer = setTimeout(() => copiedCodeNotice.value = false, 2200)
    clearTimeout(copyTimer)
    copyTimer = setTimeout(() => {
      if (button.isConnected) button.textContent = 'Salin kode'
    }, 1600)
  } catch {
    modelScopeBindingRequired.value = false
    errorMessage.value = 'Clipboard tidak tersedia di browser ini.'
  }
}

async function sendMessage(overrideText, retryContext = null) {
  const textSource = retryContext?.userMessage.content ?? (typeof overrideText === 'string' ? overrideText : input.value)
  const text = textSource.trim()
  const attachments = retryContext
    ? retryContext.userMessage.attachments || []
    : overrideText === undefined
      ? pendingAttachments.value.map(({ id, name, type, kind, size }) => ({ id, name, type, kind, size }))
      : []
  if ((!text && !attachments.length) || isGenerating.value) return
  const messageContent = text || 'Tolong analisis lampiran yang saya kirim.'
  errorMessage.value = ''
  attachmentNotice.value = ''
  modelScopeBindingRequired.value = false
  visionModelSelectionSuggested.value = false
  if (!retryContext) failedRequest.value = null

  if (!isConfigured.value) {
    openProviderSettings()
    errorMessage.value = 'Hubungkan provider AI dulu untuk mulai mengirim pesan.'
    return
  }

  if (attachments.some(attachment => attachment.kind === 'image') && selectedModelSupportsVision.value === false) {
    attachmentNotice.value = `Model ${settings.value.model} tidak mendukung gambar. Pilih model bertanda Vision terlebih dahulu.`
    openModelPicker(true)
    return
  }

  let chat = retryContext?.chat || activeChat.value
  if (!chat) {
    chat = { id: crypto.randomUUID(), title: makeTitle(messageContent), createdAt: Date.now(), updatedAt: Date.now(), messages: [] }
    chats.value.unshift(chat)
    activeChatId.value = chat.id
  } else if (!chat.messages.length) {
    chat.title = makeTitle(messageContent)
  }

  const userMessage = retryContext?.userMessage || { id: crypto.randomUUID(), role: 'user', content: messageContent, attachments, createdAt: Date.now() }
  const assistantMessage = { id: crypto.randomUUID(), role: 'assistant', content: '', createdAt: Date.now() }
  if (retryContext) chat.messages.push(assistantMessage)
  else chat.messages.push(userMessage, assistantMessage)
  chat.updatedAt = Date.now()
  if (overrideText === undefined) {
    input.value = ''
    clearPendingAttachments()
  }
  resizeInput()
  isGenerating.value = true
  controller = new AbortController()

  try {
    const endpoint = `${settings.value.baseUrl.replace(/\/+$/, '')}/chat/completions`
    const headers = { 'Content-Type': 'application/json' }
    if (settings.value.apiKey.trim()) headers.Authorization = `Bearer ${settings.value.apiKey.trim()}`
    const history = await Promise.all(chat.messages
      .filter(message => message.id !== assistantMessage.id)
      .map(serializeMessageForApi))
    const response = await fetch(endpoint, {
      method: 'POST',
      headers,
      signal: controller.signal,
      body: JSON.stringify({
        model: settings.value.model,
        messages: [{ role: 'system', content: settings.value.systemPrompt }, ...history],
        temperature: Number(settings.value.temperature),
        stream: true,
      }),
    })

    if (!response.ok) {
      let details = ''
      let providerCode = ''
      try {
        const body = await response.json()
        details = body?.error?.message || body?.message || ''
        providerCode = body?.error?.code || body?.code || ''
      } catch { /* the response may not contain JSON */ }
      const requestContainsImage = history.some(message => Array.isArray(message.content) && message.content.some(part => part.type === 'image_url'))
      const modelRejectedImage = response.status === 400 && requestContainsImage && /content must be a string/i.test(details)
      visionModelSelectionSuggested.value = modelRejectedImage
      const needsModelScopeBinding = settings.value.provider === 'modelscope'
        && response.status === 403
        && /bind.{0,40}Alibaba Cloud account/i.test(String(details))
      modelScopeBindingRequired.value = needsModelScopeBinding
      const statusHint = needsModelScopeBinding
        ? 'Hubungkan akun Alibaba Cloud ke ModelScope untuk mengaktifkan API-Inference.'
        : modelRejectedImage
          ? 'Model atau endpoint ini tampaknya tidak menerima gambar. Pilih model bertanda Vision, lalu coba lagi.'
        : response.status === 401 || response.status === 403
        ? 'Periksa API key dan akses provider.'
        : response.status === 402
          ? 'Periksa kredit atau batas penggunaan akun provider.'
          : response.status === 429
            ? 'Batas permintaan tercapai. Tunggu sebentar atau pilih model lain.'
            : response.status >= 500
              ? 'Provider model mungkin sedang sibuk atau bermasalah. Coba lagi atau pilih model lain.'
              : 'Periksa ID model dan pengaturan provider.'
      const message = settings.value.provider === 'openrouter' && /provider returned error/i.test(details)
        ? 'Provider OpenRouter untuk model ini mengembalikan error'
        : details || 'Permintaan gagal'
      const code = providerCode ? `, kode ${providerCode}` : ''
      throw new Error(`${message} (HTTP ${response.status}${code}). ${statusHint}`)
    }

    if (!response.body) throw new Error('Browser tidak dapat membaca streaming dari endpoint ini.')
    const reader = response.body.getReader()
    const decoder = new TextDecoder()
    let buffer = ''
    let done = false
    while (!done) {
      const result = await reader.read()
      done = result.done
      buffer += decoder.decode(result.value || new Uint8Array(), { stream: !done })
      const lines = buffer.split(/\r?\n/)
      buffer = lines.pop() || ''
      for (const line of lines) {
        if (!line.startsWith('data:')) continue
        const payload = line.slice(5).trim()
        if (!payload || payload === '[DONE]') continue
        try {
          const chunk = JSON.parse(payload)
          const delta = chunk.choices?.[0]?.delta?.content
          if (typeof delta === 'string') assistantMessage.content += delta
          else if (Array.isArray(delta)) assistantMessage.content += delta.map(part => part.text || '').join('')
        } catch {
          // Ignore non-JSON SSE lines and keep consuming the stream.
        }
      }
      chat.updatedAt = Date.now()
    }
    if (!assistantMessage.content && !controller.signal.aborted) throw new Error('Provider mengembalikan jawaban kosong. Periksa kembali model yang dipilih.')
  } catch (error) {
    if (error.name === 'AbortError') {
      if (!assistantMessage.content) chat.messages = chat.messages.filter(message => message.id !== assistantMessage.id)
    } else {
      errorMessage.value = error.message || 'Koneksi gagal. Coba lagi atau periksa pengaturan provider.'
      failedRequest.value = { chatId: chat.id, userMessageId: userMessage.id, assistantMessageId: assistantMessage.id }
      if (!assistantMessage.content) chat.messages = chat.messages.filter(message => message.id !== assistantMessage.id)
    }
  } finally {
    isGenerating.value = false
    controller = null
    chat.updatedAt = Date.now()
    nextTick(() => scrollToBottom(true))
  }
}

async function retryFailedMessage() {
  const failed = failedRequest.value
  if (!failed || failed.chatId !== activeChatId.value) return

  const chat = chats.value.find(item => item.id === failed.chatId)
  const userMessage = chat?.messages.find(message => message.id === failed.userMessageId)
  if (!chat || !userMessage) {
    failedRequest.value = null
    errorMessage.value = 'Pesan untuk dicoba ulang tidak ditemukan.'
    return
  }

  chat.messages = chat.messages.filter(message => message.id !== failed.assistantMessageId)
  failedRequest.value = null
  errorMessage.value = ''
  await sendMessage(userMessage.content, { chat, userMessage })
}

function stopGeneration() {
  controller?.abort()
}

function resizeInput() {
  if (!inputElement.value) return
  inputElement.value.style.height = 'auto'
  inputElement.value.style.height = `${Math.min(inputElement.value.scrollHeight, 180)}px`
}

function onInputKeydown(event) {
  if (event.key === 'Enter' && !event.shiftKey && !event.isComposing) {
    event.preventDefault()
    sendMessage()
  }
}

function usePrompt(prompt) {
  input.value = prompt
  focusComposer()
  nextTick(resizeInput)
}

async function copyMessage(message) {
  try {
    await navigator.clipboard.writeText(message.content)
    copiedMessageId.value = message.id
    clearTimeout(copyTimer)
    copyTimer = setTimeout(() => copiedMessageId.value = null, 1600)
  } catch {
    modelScopeBindingRequired.value = false
    errorMessage.value = 'Clipboard tidak tersedia di browser ini.'
  }
}

const settingsDraft = ref({ ...settings.value })
function formatUsageMoney(amount) {
  if (amount == null || amount === '' || !Number.isFinite(Number(amount))) return 'Tidak tersedia'
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 4 }).format(Number(amount))
}

function formatUsageUpdatedAt(timestamp) {
  if (!timestamp) return 'Belum diperbarui'
  return new Intl.DateTimeFormat('id-ID', { dateStyle: 'medium', timeStyle: 'short' }).format(timestamp)
}

async function refreshOpenRouterUsage() {
  const apiKey = settings.value.apiKeys?.openrouter
    || (settings.value.provider === 'openrouter' ? settings.value.apiKey : '')
  if (!apiKey?.trim()) {
    openRouterUsage.value = null
    usageLastUpdated.value = null
    usageError.value = ''
    return
  }
  if (usageLoading.value) return

  usageLoading.value = true
  usageError.value = ''
  try {
    const response = await fetch('https://openrouter.ai/api/v1/key', {
      headers: { Authorization: `Bearer ${apiKey.trim()}` },
    })
    if (!response.ok) {
      if (response.status === 401 || response.status === 403) throw new Error('OpenRouter menolak API key. Periksa key di pengaturan provider.')
      throw new Error(`OpenRouter merespons HTTP ${response.status}.`)
    }
    const result = await response.json()
    if (!result?.data || typeof result.data !== 'object') throw new Error('Format data usage OpenRouter tidak dikenali.')
    openRouterUsage.value = result.data
    usageLastUpdated.value = Date.now()
  } catch (error) {
    usageError.value = error instanceof TypeError
      ? 'Tidak dapat menghubungi OpenRouter. Periksa koneksi internet atau izin CORS.'
      : error.message || 'Usage OpenRouter tidak dapat dimuat.'
  } finally {
    usageLoading.value = false
  }
}

function openUsagePage() {
  activeView.value = 'usage'
  isMobileSidebarOpen.value = false
  isModelPickerOpen.value = false
  isProfileMenuOpen.value = false
  refreshOpenRouterUsage()
}

function openUsageProviderSettings(provider) {
  openProviderSettings()
  chooseProvider(provider)
}

function openProviderSettings() {
  settingsDraft.value = { ...settings.value, apiKeys: { ...settings.value.apiKeys } }
  connectionMessage.value = ''
  connectionState.value = 'idle'
  isModelPickerOpen.value = false
  isProfileMenuOpen.value = false
  activeView.value = 'settings'
  isMobileSidebarOpen.value = false
  apiKeyVisible.value = false
  nextTick(() => {
    if (providerSettingsElement.value) providerSettingsElement.value.scrollTop = 0
  })
}

function cancelProviderSettings() {
  activeView.value = 'chat'
}

function openModelPicker(showVisionModels = false) {
  modelDraft.value = settings.value.model
  isModelPickerOpen.value = true
  modelSearch.value = showVisionModels || pendingAttachments.value.some(attachment => attachment.kind === 'image') ? 'vision' : ''
  if (settings.value.provider === 'openrouter' && !catalogLoaded.value) fetchOpenRouterModels()
}

function chooseProvider(provider) {
  const nextPreset = providerPresets[provider]
  const apiKeys = { ...settingsDraft.value.apiKeys, [settingsDraft.value.provider]: settingsDraft.value.apiKey }
  settingsDraft.value = { ...settingsDraft.value, provider, baseUrl: nextPreset.baseUrl, model: nextPreset.model, apiKeys, apiKey: apiKeys[provider] || '' }
  connectionMessage.value = ''
  connectionState.value = 'idle'
  modelSearch.value = ''
}

function selectModel(model) {
  settings.value = { ...settings.value, model: model.id }
  isModelPickerOpen.value = false
  if (visionModelSelectionSuggested.value) {
    visionModelSelectionSuggested.value = false
    errorMessage.value = `Model ${model.name} dipilih. Tekan "Coba lagi" untuk mengirim ulang gambar.`
  }
}

function saveManualModel() {
  const model = modelDraft.value.trim()
  if (!model) return
  settings.value = { ...settings.value, model }
  isModelPickerOpen.value = false
}

function toggleTheme() {
  theme.value = theme.value === 'dark' ? 'light' : 'dark'
}

async function fetchOpenRouterModels() {
  if (catalogLoading.value) return
  catalogLoading.value = true
  catalogError.value = ''
  try {
    const response = await fetch('https://openrouter.ai/api/v1/models')
    if (!response.ok) throw new Error(`Katalog merespons ${response.status}.`)
    const result = await response.json()
    if (!Array.isArray(result.data)) throw new Error('Format katalog model tidak dikenali.')
    const chatModels = result.data
      .filter(model => model.architecture?.input_modalities?.includes('text') && model.architecture?.output_modalities?.includes('text') && !/:batch$|:tee$/.test(model.id))
      .map(model => ({
        id: model.id,
        name: model.name,
        description: model.description || '',
        contextLength: model.context_length || 0,
        isFree: model.pricing?.prompt != null && model.pricing?.completion != null
          && Number.isFinite(Number(model.pricing.prompt)) && Number.isFinite(Number(model.pricing.completion))
          && Number(model.pricing.prompt) === 0 && Number(model.pricing.completion) === 0,
        isOpenWeight: Boolean(model.is_open_weight),
        supportsVision: model.architecture?.input_modalities?.includes('image') || false,
        supportsCoding: /coder|coding|codestral|devstral|starcoder|codegemma/i.test(`${model.id} ${model.name}`),
      }))
    if (!chatModels.length) throw new Error('Tidak ada model chat yang cocok di katalog.')
    modelCatalog.value = chatModels
    catalogLoaded.value = true
  } catch (error) {
    catalogError.value = error.message || 'Katalog model tidak dapat dimuat.'
  } finally {
    catalogLoading.value = false
  }
}

function saveSettings() {
  const apiKeys = { ...settingsDraft.value.apiKeys, [settingsDraft.value.provider]: settingsDraft.value.apiKey }
  settings.value = { ...settingsDraft.value, apiKeys, baseUrl: settingsDraft.value.baseUrl.trim().replace(/\/+$/, ''), model: settingsDraft.value.model.trim() }
  activeView.value = 'chat'
  errorMessage.value = ''
}

async function testConnection() {
  connectionState.value = 'testing'
  connectionMessage.value = ''
  try {
    const headers = {}
    if (settingsDraft.value.apiKey.trim()) headers.Authorization = `Bearer ${settingsDraft.value.apiKey.trim()}`
    const url = `${settingsDraft.value.baseUrl.trim().replace(/\/+$/, '')}/models`
    const response = await fetch(url, { headers })
    if (!response.ok) throw new Error(`Server merespons ${response.status}.`)
    connectionState.value = 'success'
    connectionMessage.value = 'Koneksi berhasil. Endpoint dapat dijangkau.'
  } catch (error) {
    connectionState.value = 'error'
    connectionMessage.value = error.message.includes('Failed to fetch')
      ? 'Tidak dapat menjangkau endpoint. Periksa URL dan izin CORS provider.'
      : error.message
  }
}

function onGlobalKeydown(event) {
  if ((event.ctrlKey || event.metaKey) && event.key.toLowerCase() === 'k') {
    event.preventDefault()
    isSearching.value = true
    isMobileSidebarOpen.value = true
    nextTick(() => searchElement.value?.focus())
  }
  if (event.key === 'Escape') {
    isModelPickerOpen.value = false
    isProfileMenuOpen.value = false
    isMobileSidebarOpen.value = false
  }
}

function onGlobalPointerdown(event) {
  if (!profileMenuElement.value?.contains(event.target)) isProfileMenuOpen.value = false
}

onMounted(() => {
  window.addEventListener('keydown', onGlobalKeydown)
  window.addEventListener('pointerdown', onGlobalPointerdown)
})
onBeforeUnmount(() => {
  window.removeEventListener('keydown', onGlobalKeydown)
  window.removeEventListener('pointerdown', onGlobalPointerdown)
  controller?.abort()
  clearTimeout(copyTimer)
  clearTimeout(copiedCodeTimer)
  pendingAttachments.value.forEach(attachment => {
    if (attachment.previewUrl) URL.revokeObjectURL(attachment.previewUrl)
  })
})
</script>

<template>
  <div class="app-shell" :class="{ 'theme-dark': theme === 'dark', 'sidebar-collapsed': isSidebarCollapsed, 'sidebar-resizing': isSidebarResizing }" :style="{ '--sidebar-current-width': sidebarCssWidth }">
    <div v-if="isMobileSidebarOpen" class="mobile-scrim" @click="isMobileSidebarOpen = false"></div>
    <aside class="sidebar" :class="{ 'sidebar-open': isMobileSidebarOpen }">
      <div class="sidebar-top">
        <a class="brand" href="#" aria-label="Nexa beranda" @click.prevent="newChat">
          <span class="brand-mark"><Sparkles :size="17" stroke-width="2.2" /></span>
          <span class="brand-name">nexa<span class="brand-period">.</span></span>
          <span class="brand-beta">AI</span>
        </a>
        <button class="icon-button sidebar-close" aria-label="Tutup navigasi" @click="isMobileSidebarOpen = false"><X :size="18" /></button>
      </div>

      <div class="sidebar-actions">
        <button class="new-chat-button" title="Chat baru" aria-label="Chat baru" @click="newChat">
          <span class="new-chat-icon"><Plus :size="17" /></span><span>Chat baru</span><kbd>⌘ K</kbd>
        </button>
        <button class="nav-button" :class="{ 'nav-button-active': isSearching }" title="Cari percakapan" aria-label="Cari percakapan" @click="toggleSearch">
          <Search :size="16" /><span>Cari percakapan</span><kbd>⌘ K</kbd>
        </button>
        <div v-if="isSearching" class="search-wrap">
          <Search :size="15" />
          <input ref="searchElement" v-model="searchQuery" placeholder="Cari chat..." aria-label="Cari percakapan" />
          <button aria-label="Tutup pencarian" @click="isSearching = false; searchQuery = ''"><X :size="14" /></button>
        </div>
      </div>

      <div class="history-area">
        <div class="section-label"><span>Riwayat</span><span v-if="chats.length" class="history-count">{{ chats.length }}</span></div>
        <div v-if="!chatGroups.length" class="empty-history">
          <div class="empty-history-icon"><History :size="17" /></div>
          <p>{{ searchQuery ? 'Tidak ada percakapan yang cocok.' : 'Percakapanmu akan muncul di sini.' }}</p>
        </div>
        <div v-for="group in chatGroups" :key="group.title" class="history-group">
          <div class="history-group-title">{{ group.title }}</div>
          <div v-for="chat in group.chats" :key="chat.id" class="history-item" :class="{ 'history-item-active': activeChatId === chat.id }" role="button" tabindex="0" :title="chat.title" @click="selectChat(chat.id)" @keydown.enter="selectChat(chat.id)">
            <MessageSquare :size="15" class="history-item-icon" />
            <span class="history-item-title">{{ chat.title }}</span>
            <button class="delete-chat" :aria-label="`Hapus ${chat.title}`" @click.stop="removeChat(chat.id)"><Trash2 :size="14" /></button>
          </div>
        </div>
      </div>

      <div class="sidebar-footer">
        <button class="provider-card" :title="`Pengaturan ${providerLabel}`" :aria-label="`Pengaturan ${providerLabel}`" @click="openProviderSettings">
          <span class="provider-avatar"><Zap :size="15" /></span>
          <span class="provider-copy"><span class="provider-name">{{ providerLabel }}</span><span class="provider-status"><i :class="{ connected: isConfigured }"></i>{{ isConfigured ? settings.model : 'Belum terhubung' }}</span></span>
          <Settings2 :size="16" class="provider-settings-icon" />
        </button>
        <div class="account-row"><div class="account-avatar">N</div><div class="account-copy"><strong>Workspace pribadi</strong><span>Tanpa akun, tersimpan lokal</span></div><button class="icon-button more-button" aria-label="Pengaturan provider" @click="openProviderSettings"><Ellipsis :size="18" /></button></div>
      </div>
    </aside>
    <div
      class="sidebar-resizer"
      role="separator"
      aria-orientation="vertical"
      aria-label="Ubah lebar sidebar"
      :aria-valuemin="MIN_SIDEBAR_WIDTH"
      :aria-valuemax="MAX_SIDEBAR_WIDTH"
      :aria-valuenow="sidebarWidth"
      :tabindex="isSidebarCollapsed ? -1 : 0"
      @pointerdown="startSidebarResize"
      @pointermove="resizeSidebar"
      @pointerup="stopSidebarResize"
      @pointercancel="stopSidebarResize"
      @keydown.left.prevent="adjustSidebarWidth(-20)"
      @keydown.right.prevent="adjustSidebarWidth(20)"
    ></div>

    <main class="main-panel">
      <header class="topbar">
        <div class="topbar-left">
          <button class="icon-button sidebar-toggle" :title="isSidebarCollapsed ? 'Perluas sidebar' : 'Ciutkan sidebar'" :aria-label="isSidebarCollapsed ? 'Perluas sidebar' : 'Ciutkan sidebar'" @click="toggleSidebar"><ChevronDown :size="18" class="sidebar-toggle-icon" /></button>
          <button class="icon-button mobile-menu" aria-label="Buka navigasi" @click="isMobileSidebarOpen = true"><Menu :size="19" /></button>
          <div class="breadcrumb"><span>Workspace</span><span class="breadcrumb-slash">/</span><strong>{{ activeView === 'settings' ? 'Pengaturan provider' : activeView === 'usage' ? 'Monitoring usage' : activeChat?.title || 'Chat baru' }}</strong><ChevronDown v-if="activeView === 'chat'" :size="14" /></div>
        </div>
        <div class="topbar-right">
          <button v-if="activeView === 'chat'" class="model-chip" aria-label="Pilih model AI" @click="openModelPicker()"><span class="model-chip-dot" :class="{ 'dot-ready': isConfigured }"></span><span>{{ settings.model || 'Pilih model' }}</span><ChevronDown :size="13" /></button>
          <button v-if="activeView === 'chat'" class="icon-button top-settings" aria-label="Pengaturan provider" title="Pengaturan provider" @click="openProviderSettings"><Settings2 :size="17" /></button>
          <button class="icon-button theme-toggle" :aria-label="theme === 'dark' ? 'Aktifkan tema terang' : 'Aktifkan tema gelap'" :aria-pressed="theme === 'dark'" :title="theme === 'dark' ? 'Aktifkan tema terang' : 'Aktifkan tema gelap'" @click="toggleTheme"><Sun v-if="theme === 'dark'" :size="17" /><Moon v-else :size="17" /></button>
          <div ref="profileMenuElement" class="profile-menu-wrap">
            <button class="profile-menu-trigger" type="button" aria-label="Menu workspace" :aria-expanded="isProfileMenuOpen" aria-haspopup="menu" @click="isProfileMenuOpen = !isProfileMenuOpen"><span class="profile-menu-avatar">N</span><ChevronDown :size="13" /></button>
            <Transition name="profile-menu">
              <div v-if="isProfileMenuOpen" class="profile-menu" role="menu" aria-label="Menu workspace">
                <div class="profile-menu-summary"><span class="profile-menu-avatar">N</span><span><strong>Workspace pribadi</strong><small>Tanpa akun, tersimpan lokal</small></span></div>
                <div class="profile-menu-divider"></div>
                <button type="button" role="menuitem" @click="openUsagePage"><Activity :size="15" />Monitoring usage</button>
                <button type="button" role="menuitem" @click="openProviderSettings"><Settings2 :size="15" />Pengaturan provider</button>
              </div>
            </Transition>
          </div>
        </div>
      </header>

      <template v-if="activeView === 'chat'">
      <section ref="conversationElement" class="conversation-scroll" :class="{ 'has-messages': messages.length }">
        <div v-if="!messages.length" class="welcome-view">
          <div class="welcome-kicker"><span class="kicker-sparkle"><Sparkles :size="13" /></span> YOUR AI WORKSPACE <span class="kicker-line"></span></div>
          <div class="welcome-icon-wrap"><div class="welcome-icon"><Sparkles :size="26" stroke-width="1.6" /></div><span class="welcome-orbit orbit-one"></span><span class="welcome-orbit orbit-two"></span></div>
          <h1>Halo, apa yang ingin<br /><span>kamu buat hari ini?</span></h1>
          <p class="welcome-subtitle">Tempat untuk berpikir, menulis, dan membangun sesuatu yang hebat.</p>

          <div v-if="!isConfigured" class="connect-banner">
            <span class="connect-icon"><Zap :size="17" /></span>
            <div class="connect-copy"><strong>Sambungkan model AI pilihanmu</strong><span>Tanpa akun Nexa. Gunakan API key atau server AI lokal.</span></div>
            <button @click="openProviderSettings">Atur koneksi <ExternalLink :size="14" /></button>
          </div>

          <div class="suggestion-grid">
            <button class="suggestion-card" @click="usePrompt('Bantu saya menyusun rencana belajar yang realistis untuk minggu ini.')"><span class="suggestion-icon icon-sky"><FileText :size="16" /></span><span class="suggestion-text"><strong>Rencanakan sesuatu</strong><small>Buat langkah yang jelas dan realistis</small></span><ArrowUp :size="15" class="suggestion-arrow" /></button>
            <button class="suggestion-card" @click="usePrompt('Jelaskan konsep machine learning dengan analogi sederhana dan contoh sehari-hari.')"><span class="suggestion-icon icon-peach"><Sparkles :size="16" /></span><span class="suggestion-text"><strong>Pelajari hal baru</strong><small>Uraikan topik yang rumit dengan mudah</small></span><ArrowUp :size="15" class="suggestion-arrow" /></button>
            <button class="suggestion-card" @click="usePrompt('Bantu saya menulis email profesional yang singkat untuk mengajukan jadwal meeting.')"><span class="suggestion-icon icon-blue"><MessageSquare :size="16" /></span><span class="suggestion-text"><strong>Tulis lebih baik</strong><small>Mulai dari ide, jadi tulisan yang rapi</small></span><ArrowUp :size="15" class="suggestion-arrow" /></button>
            <button class="suggestion-card" @click="usePrompt('Berikan saya lima ide proyek kecil untuk belajar pemrograman web.')"><span class="suggestion-icon icon-green"><Zap :size="16" /></span><span class="suggestion-text"><strong>Cari inspirasi</strong><small>Temukan ide segar untuk proyekmu</small></span><ArrowUp :size="15" class="suggestion-arrow" /></button>
          </div>
        </div>

        <div v-else class="message-list">
          <div v-for="(message, index) in messages" :key="message.id" class="message-row" :class="`message-${message.role}`">
            <template v-if="message.role === 'user'">
              <div class="user-message-wrap"><div v-if="message.content" class="user-message-bubble">{{ message.content }}</div><div v-if="message.attachments?.length" class="message-attachments"><span v-for="attachment in message.attachments" :key="attachment.id" class="message-attachment"><ImageIcon v-if="attachment.kind === 'image'" :size="13" /><FileText v-else :size="13" /><span>{{ attachment.name }}</span></span></div><span class="message-time">{{ formatTime(message.createdAt) }}</span></div>
              <div class="message-avatar user-avatar">N</div>
            </template>
            <template v-else>
              <div class="message-avatar assistant-avatar"><Sparkles :size="16" /></div>
              <div class="assistant-message-wrap">
                <div class="assistant-message-head"><strong>Nexa</strong><span class="answer-model">{{ settings.model }}</span><span class="answer-time">{{ formatTime(message.createdAt) }}</span></div>
                <div v-if="message.content" class="markdown-content" v-html="renderMarkdown(message.content)" @click="copyCodeBlock"></div>
                <div v-else-if="isGenerating && index === messages.length - 1" class="thinking-indicator"><span></span><span></span><span></span><em>Sedang berpikir</em></div>
                <div v-if="message.content" class="message-tools"><button @click="copyMessage(message)"><Check v-if="copiedMessageId === message.id" :size="14" /><Copy v-else :size="14" />{{ copiedMessageId === message.id ? 'Tersalin' : 'Salin' }}</button><button v-if="index === messages.length - 1 && !isGenerating" @click="sendMessage(messages[messages.length - 2]?.content)"><History :size="14" />Coba lagi</button></div>
              </div>
            </template>
          </div>
          <div v-if="errorMessage" class="error-banner"><CircleHelp :size="16" /><span>{{ errorMessage }}<a v-if="modelScopeBindingRequired" class="error-help-link" :href="modelScopeAccountUrl" target="_blank" rel="noopener noreferrer"><ExternalLink :size="12" />Tautkan akun Alibaba Cloud</a></span><button v-if="visionModelSelectionSuggested" class="retry-button" @click="openModelPicker(true)"><ImageIcon :size="13" />Pilih model Vision</button><button v-if="canRetryFailedMessage" class="retry-button" @click="retryFailedMessage"><RefreshCw :size="13" />Coba lagi</button><button @click="errorMessage = ''; openProviderSettings()">Pengaturan</button></div>
        </div>
      </section>

      <div class="composer-zone">
        <div class="composer-shell" :class="{ 'composer-focused': input.length, 'composer-drag-over': isDragOverComposer }" @dragenter="handleComposerDragEnter" @dragover="handleComposerDragOver" @dragleave="handleComposerDragLeave" @drop="handleComposerDrop">
          <input ref="attachmentInput" class="attachment-input" type="file" multiple accept="image/jpeg,image/png,image/webp,image/gif,application/pdf,.txt,.md,.csv,.json,.xml,.yaml,.yml,.log,.js,.jsx,.ts,.tsx,.py,.html,.css,.sql,.sh,.go,.rs,.java,.c,.cpp,.h,.hpp" aria-label="Pilih foto atau file" @change="handleAttachmentSelection" />
          <div v-if="isDragOverComposer" class="composer-drop-indicator" aria-hidden="true"><Paperclip :size="18" /><span>Lepaskan file untuk melampirkan</span></div>
          <div v-if="pendingAttachments.length" class="attachment-tray">
            <div v-for="attachment in pendingAttachments" :key="attachment.id" class="attachment-chip">
              <img v-if="attachment.previewUrl" :src="attachment.previewUrl" :alt="`Pratinjau ${attachment.name}`" />
              <span v-else class="attachment-file-icon"><FileText :size="16" /></span>
              <span class="attachment-chip-copy"><strong>{{ attachment.name }}</strong><small>{{ formatAttachmentSize(attachment.size) }}</small></span>
              <button type="button" :aria-label="`Hapus lampiran ${attachment.name}`" @click="removePendingAttachment(attachment)"><X :size="14" /></button>
            </div>
          </div>
          <p v-if="attachmentNotice" class="attachment-notice" role="alert">{{ attachmentNotice }}</p>
          <p v-if="pendingAttachments.length" class="attachment-help">Foto perlu model vision. PDF dan file teks/kode dibaca di perangkat sebelum dikirim.</p>
          <textarea ref="inputElement" v-model="input" rows="1" placeholder="Tanyakan apa saja..." aria-label="Tulis pesan" @input="resizeInput" @keydown="onInputKeydown" @paste="handleComposerPaste"></textarea>
          <div class="composer-bottom"><div class="composer-tools"><button class="composer-tool" type="button" aria-label="Lampirkan foto atau file" title="Lampirkan foto, PDF, atau file teks/kode · bisa drag-and-drop atau paste gambar" @click="attachmentInput?.click()"><Paperclip :size="16" /></button><span class="composer-separator"></span><button class="composer-tool model-select-tool" aria-label="Pilih model AI" @click="openModelPicker()"><span class="tiny-sparkle"><Sparkles :size="13" /></span>{{ settings.model || 'Pilih model' }}<ChevronDown :size="12" /></button></div><span class="composer-attachment-hint">Tarik file atau paste gambar</span><div class="composer-send-wrap"><span class="enter-hint">↵ <span>kirim</span></span><button v-if="isGenerating" class="send-button stop-button" aria-label="Hentikan respons" @click="stopGeneration"><Square :size="14" fill="currentColor" /></button><button v-else class="send-button" aria-label="Kirim pesan" :disabled="!input.trim() && !pendingAttachments.length" @click="sendMessage()"><ArrowUp :size="18" stroke-width="2.4" /></button></div></div>
        </div>
        <div class="composer-disclaimer"><span>AI bisa membuat kesalahan. Periksa kembali informasi penting.</span><span class="privacy-note"><CheckCheck :size="12" /> Data chat tersimpan di perangkat ini</span></div>
      </div>
      </template>

        <section v-else-if="activeView === 'settings'" ref="providerSettingsElement" class="provider-settings-page">
          <div class="provider-settings-content">
            <div class="settings-page-heading">
              <div><span class="settings-page-kicker">PREFERENSI AI</span><h1>Pengaturan provider</h1><p>Atur koneksi dan API key di sini. Setelah tersimpan, pilih model dari tombol model di top bar atau composer.</p></div>
              <button class="settings-back-button" @click="cancelProviderSettings"><ArrowUp :size="15" />Kembali ke chat</button>
            </div>

            <section class="settings-page-card">
              <div class="settings-card-heading"><span class="settings-card-icon"><Zap :size="17" /></span><div><h2>Pilih provider</h2><p>Pilih layanan yang akan digunakan untuk chat.</p></div></div>
              <div class="provider-options">
                <button v-for="provider in ['openrouter', 'groq', 'modelscope', 'huggingface', 'cerebras', 'nvidia', 'ollama', 'custom']" :key="provider" class="provider-option" :class="{ selected: settingsDraft.provider === provider }" @click="chooseProvider(provider)"><span class="provider-option-icon"><Zap v-if="provider !== 'ollama'" :size="15" /><span v-else class="ollama-mark">O</span></span><span><strong>{{ providerPresets[provider].name }}</strong><small>{{ providerPresets[provider].description }}</small></span><span class="radio-dot"></span></button>
              </div>
            </section>

            <section class="settings-page-card">
              <div class="settings-card-heading"><span class="settings-card-icon"><Settings2 :size="17" /></span><div><h2>Koneksi {{ providerPresets[settingsDraft.provider].name }}</h2><p>{{ providerNote }}</p></div></div>
              <div class="field-grid">
                <label class="setting-field field-full"><span class="field-label">Base URL</span><input v-model="settingsDraft.baseUrl" type="url" placeholder="https://api.example.com/v1" autocomplete="url" /></label>
                <label class="setting-field field-full"><span class="field-label">API key <span>{{ providerPresets[settingsDraft.provider]?.keyRequired ? 'wajib' : 'opsional' }} · tersimpan per provider</span></span><div class="input-with-action"><input v-model="settingsDraft.apiKey" :type="apiKeyVisible ? 'text' : 'password'" placeholder="Tempel API key" autocomplete="off" /><button type="button" @click="apiKeyVisible = !apiKeyVisible">{{ apiKeyVisible ? 'Sembunyikan' : 'Lihat' }}</button></div><a v-if="providerGuides[settingsDraft.provider]" class="credential-link" :href="providerGuides[settingsDraft.provider].url" target="_blank" rel="noopener noreferrer"><ExternalLink :size="12" />{{ providerGuides[settingsDraft.provider].label }}</a></label>
                <label class="setting-field"><span class="field-label">Temperature <span>{{ settingsDraft.temperature }}</span></span><input v-model.number="settingsDraft.temperature" type="range" min="0" max="2" step="0.1" /></label>
                <label class="setting-field field-full"><span class="field-label">Instruksi sistem <span>opsional</span></span><textarea v-model="settingsDraft.systemPrompt" rows="3" placeholder="Bagaimana AI harus merespons?" /></label>
              </div>
              <div class="connection-note"><span class="note-icon"><CircleHelp :size="15" /></span><p><strong>Tanpa akun Nexa.</strong> API key dan riwayat tersimpan di browser ini; jangan bagikan key-mu.</p></div>
              <div v-if="connectionMessage" class="connection-result" :class="`connection-${connectionState}`"><Check v-if="connectionState === 'success'" :size="15" /><CircleHelp v-else :size="15" />{{ connectionMessage }}</div>
            </section>

            <footer class="settings-page-actions">
              <button v-if="providerPresets[settingsDraft.provider].supportsModelList !== false" class="test-button" :disabled="connectionState === 'testing' || !settingsDraft.baseUrl" @click="testConnection"><span v-if="connectionState === 'testing'" class="mini-spinner"></span><Zap v-else :size="15" />{{ connectionState === 'testing' ? 'Menguji...' : 'Uji koneksi' }}</button><span v-else class="test-button-hint">Koneksi diuji saat chat pertama</span>
              <div class="modal-footer-right"><button class="cancel-button" @click="cancelProviderSettings">Batal</button><button class="save-button" @click="saveSettings">Simpan pengaturan <Check :size="15" /></button></div>
            </footer>
          </div>
        </section>

        <section v-else class="usage-page">
          <div class="usage-content">
            <div class="settings-page-heading">
              <div><span class="settings-page-kicker">PEMANTAUAN API</span><h1>Monitoring usage</h1><p>Lihat pemakaian dan sisa limit provider yang dapat diperiksa dengan aman.</p></div>
              <div class="usage-heading-actions">
                <button class="settings-back-button" @click="activeView = 'chat'"><ArrowUp :size="15" />Kembali ke chat</button>
                <button class="catalog-refresh usage-refresh" :disabled="usageLoading || !hasOpenRouterApiKey" @click="refreshOpenRouterUsage"><RefreshCw :size="14" :class="{ 'is-spinning': usageLoading }" />{{ usageLoading ? 'Memuat' : 'Perbarui' }}</button>
              </div>
            </div>

            <section class="settings-page-card usage-live-card">
              <div class="settings-card-heading"><span class="settings-card-icon"><Activity :size="17" /></span><div><h2>Usage OpenRouter</h2><p>Data langsung dari API resmi OpenRouter untuk API key yang tersimpan di Nexa.</p></div></div>
              <div v-if="!hasOpenRouterApiKey" class="usage-state"><p>API key OpenRouter belum tersimpan, jadi Nexa belum bisa membaca usage akun ini.</p><button class="save-button" @click="openUsageProviderSettings('openrouter')">Atur API key OpenRouter <ExternalLink :size="14" /></button></div>
              <div v-else-if="usageError" class="usage-state usage-state-error" role="alert"><p>{{ usageError }}</p><button class="test-button" :disabled="usageLoading" @click="refreshOpenRouterUsage"><RefreshCw :size="14" />Coba lagi</button></div>
              <div v-else-if="usageLoading && !openRouterUsage" class="usage-state"><span class="mini-spinner"></span><p>Mengambil data usage dari OpenRouter...</p></div>
              <div v-else-if="openRouterUsage" class="usage-data">
                <div class="usage-metrics">
                  <article><span>Total usage</span><strong>{{ formatUsageMoney(openRouterUsage.usage) }}</strong><small>Akumulasi penggunaan key</small></article>
                  <article><span>Hari ini</span><strong>{{ formatUsageMoney(openRouterUsage.usage_daily) }}</strong><small>Usage harian</small></article>
                  <article><span>Minggu ini</span><strong>{{ formatUsageMoney(openRouterUsage.usage_weekly) }}</strong><small>Usage mingguan</small></article>
                  <article><span>Bulan ini</span><strong>{{ formatUsageMoney(openRouterUsage.usage_monthly) }}</strong><small>Usage bulanan</small></article>
                  <article><span>Sisa limit key</span><strong>{{ formatUsageMoney(openRouterUsage.limit_remaining) }}</strong><small v-if="openRouterUsage.limit != null">Batas key: {{ formatUsageMoney(openRouterUsage.limit) }}</small><small v-else>Limit pengeluaran tidak tersedia</small></article>
                </div>
                <div v-if="openRouterLimitProgress !== null" class="usage-limit">
                  <div><strong>Penggunaan terhadap limit key</strong><span>{{ openRouterLimitProgress.toFixed(1) }}%</span></div>
                  <div class="usage-progress"><span :style="{ width: `${openRouterLimitProgress}%` }"></span></div>
                </div>
                <p class="usage-updated">Terakhir diperbarui: {{ formatUsageUpdatedAt(usageLastUpdated) }} · Tidak ada API key yang ditampilkan.</p>
              </div>
              <div v-else class="usage-state"><p>Belum ada data usage. Tekan Perbarui untuk mengambilnya dari OpenRouter.</p></div>
            </section>

            <section class="settings-page-card">
              <div class="settings-card-heading"><span class="settings-card-icon"><Zap :size="17" /></span><div><h2>Provider lainnya</h2><p>Untuk menjaga akurasi dan keamanan, Nexa hanya mengambil usage langsung dari OpenRouter. Provider lain bisa dilihat lewat dashboard resminya.</p></div></div>
              <div class="usage-provider-grid">
                <article v-for="provider in usageProviders" :key="provider.id" class="usage-provider-card">
                  <div class="usage-provider-heading"><strong>{{ provider.name }}</strong><span :class="provider.hasKey ? 'usage-key-saved' : 'usage-key-missing'">{{ provider.id === 'ollama' ? 'Lokal' : provider.hasKey ? 'Key tersimpan' : 'Belum terhubung' }}</span></div>
                  <p>{{ provider.description }}</p>
                  <div class="usage-provider-actions">
                    <a v-if="provider.url" :href="provider.url" target="_blank" rel="noopener noreferrer">{{ provider.urlLabel }} <ExternalLink :size="12" /></a>
                    <button v-if="provider.id !== 'openrouter' && provider.id !== 'ollama'" type="button" @click="openUsageProviderSettings(provider.id)">Atur provider</button>
                  </div>
                </article>
              </div>
              <p class="usage-privacy-note"><CircleHelp :size="14" /> API key tidak dikirim ke layanan monitoring pihak ketiga. Provider selain OpenRouter tidak menyediakan endpoint usage yang dapat dipakai Nexa secara seragam; dashboard resmi mungkin memerlukan login provider.</p>
            </section>
          </div>
        </section>
    </main>

    <Transition name="modal">
      <div v-if="isModelPickerOpen" class="modal-backdrop" @click.self="isModelPickerOpen = false">
        <section class="model-picker-modal" role="dialog" aria-modal="true" aria-labelledby="model-picker-title">
          <header class="modal-header"><div class="modal-title-wrap"><span class="modal-title-icon"><Sparkles :size="18" /></span><div><h2 id="model-picker-title">Pilih model</h2><p>{{ providerLabel }} · pilih model untuk percakapanmu.</p></div></div><button class="icon-button" aria-label="Tutup" @click="isModelPickerOpen = false"><X :size="18" /></button></header>
          <div class="model-picker-content">
            <section v-if="providerModelCatalog" class="model-browser" :aria-label="providerModelCatalog.title">
              <div class="model-browser-heading"><label class="field-label">{{ providerModelCatalog.title }} <span>{{ filteredProviderModels.length }} pilihan</span></label></div>
              <div class="model-search"><Search :size="14" /><input v-model="modelSearch" type="search" :placeholder="providerModelCatalog.searchPlaceholder" :aria-label="`Cari model ${providerLabel}`" /><span>{{ filteredProviderModels.length }}</span></div>
              <div class="model-browser-list">
                <button v-for="model in filteredProviderModels" :key="model.id" class="model-option" :class="{ 'model-option-selected': settings.model === model.id }" @click="selectModel(model)">
                  <span class="model-option-copy"><strong>{{ model.name }}</strong><small>{{ model.id }}</small></span>
                  <span class="model-option-meta"><span :class="model.supportsVision ? 'model-vision' : 'model-provider-tag'">{{ model.supportsVision ? 'Vision' : providerModelCatalog.tag }}</span><span v-if="model.supportsCoding" class="model-coding">Coding</span><small>{{ model.details || (model.isOpenWeight ? 'Open-weight' : 'Model ID') }}<template v-if="model.contextLength"> · {{ (model.contextLength / 1000).toFixed(0) }}K konteks</template></small></span>
                </button>
                <p v-if="!filteredProviderModels.length" class="model-empty">Tidak ada model gratis terverifikasi di katalog ini. Model berbayar atau yang harganya tidak diketahui disembunyikan; ID manual tetap tersedia.</p>
              </div>
              <p class="catalog-caption">{{ providerModelCatalog.note }}</p>
            </section>
            <section v-if="settings.provider === 'openrouter'" class="model-browser" aria-label="Katalog model OpenRouter">
              <div class="model-browser-heading">
                <label class="field-label">Model gratis OpenRouter <span>{{ filteredModels.length }} pilihan</span></label>
                <button class="catalog-refresh" :disabled="catalogLoading" aria-label="Muat ulang katalog model" title="Muat ulang katalog" @click="fetchOpenRouterModels"><RefreshCw :size="13" :class="{ 'is-spinning': catalogLoading }" />{{ catalogLoading ? 'Memuat' : 'Perbarui' }}</button>
              </div>
              <div class="model-search"><Search :size="14" /><input v-model="modelSearch" type="search" placeholder="Cari model gratis: Gemma, Nemotron..." aria-label="Cari model gratis OpenRouter" /><span>{{ filteredModels.length }}</span></div>
              <div class="model-browser-list">
                <button v-for="model in filteredModels" :key="model.id" class="model-option" :class="{ 'model-option-selected': settings.model === model.id }" @click="selectModel(model)">
                  <span class="model-option-copy"><strong>{{ model.name }}</strong><small>{{ model.id }}</small></span>
                  <span class="model-option-meta"><span :class="model.isFree ? 'model-free' : 'model-paid'">{{ model.isFree ? 'Gratis' : 'Berbayar' }}</span><span v-if="model.supportsCoding" class="model-coding">Coding</span><span v-if="model.supportsVision" class="model-vision">Vision</span><small>{{ model.license || (model.isOpenWeight ? 'Open-weight' : 'Proprietary') }}<template v-if="model.contextLength"> · {{ (model.contextLength / 1000).toFixed(0) }}K konteks</template></small></span>
                </button>
                <p v-if="!filteredModels.length" class="model-empty">Tidak ada model yang cocok. Coba kata kunci lain.</p>
              </div>
              <p v-if="catalogError" class="catalog-error">Katalog online gagal dimuat: {{ catalogError }} Daftar pilihan offline tetap tersedia.</p>
              <p v-else class="catalog-caption">{{ catalogLoaded ? 'Hanya model dengan harga input dan output $0 yang ditampilkan dari katalog OpenRouter.' : 'Pilihan gratis tersedia offline; perbarui untuk memuat katalog terbaru.' }} Batas penggunaan provider tetap berlaku.</p>
            </section>
            <details class="model-manual-select">
              <summary>Masukkan ID model manual</summary>
              <label class="field-label">ID model <span>{{ providerLabel }}</span></label>
              <input v-model="modelDraft" type="text" placeholder="contoh: nama-model-provider" autocomplete="off" @keydown.enter.prevent="saveManualModel" />
              <button class="save-button" :disabled="!modelDraft.trim()" @click="saveManualModel">Gunakan model ini <Check :size="15" /></button>
            </details>
          </div>
        </section>
      </div>
    </Transition>

    <Transition name="copy-toast">
      <div v-if="copiedCodeNotice" class="copy-toast" role="status" aria-live="polite" aria-atomic="true">
        <span class="copy-toast-icon"><CheckCheck :size="17" /></span>
        <span>Kode berhasil disalin ke clipboard</span>
      </div>
    </Transition>
  </div>
</template>
