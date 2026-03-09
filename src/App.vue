<script setup lang="ts">
import { computed, ref } from 'vue'

type CachePolicy = 'max-age' | 'no-cache' | 'no-store'
type SourceType = 'network' | 'cache validation' | 'memory cache'

type NetworkEntry = {
  id: number
  method: 'GET'
  path: '/api/data'
  status: 200 | 304
  source: SourceType
  detail: string
}

type ResponseSnapshot = {
  status: 200 | 304
  source: SourceType
  body: string
  requestHeaders: string[]
  responseHeaders: string[]
}

type ServerState = {
  version: number
  etag: string
  lastModified: string
  body: string
}

type BrowserCache = {
  body: string
  etag?: string
  lastModified?: string
  expiresAt?: number
}

const cachePolicy = ref<CachePolicy>('max-age')
const useEtag = ref(true)
const useLastModified = ref(true)

const networkLog = ref<NetworkEntry[]>([])
const response = ref<ResponseSnapshot | null>(null)

let requestId = 0
let fakeNow = Date.now()

const server = ref<ServerState>(createServerState(1))
const browserCache = ref<BrowserCache | null>(null)

const policyHeader = computed(() => {
  if (cachePolicy.value === 'max-age') return 'Cache-Control: max-age=60'
  if (cachePolicy.value === 'no-cache') return 'Cache-Control: no-cache'
  return 'Cache-Control: no-store'
})

function createServerState(version: number): ServerState {
  const updatedAt = new Date(Date.now() - 90_000)
  return {
    version,
    etag: `"data-v${version}"`,
    lastModified: updatedAt.toUTCString(),
    body: JSON.stringify(
      {
        message: 'Hello from /api/data',
        version,
        updatedAt: updatedAt.toISOString()
      },
      null,
      2
    )
  }
}

function sendRequest() {
  fakeNow += 15_000

  const requestHeaders: string[] = []
  const responseHeaders: string[] = [policyHeader.value]

  const hasFreshMaxAgeCache =
    cachePolicy.value === 'max-age' &&
    browserCache.value &&
    typeof browserCache.value.expiresAt === 'number' &&
    fakeNow <= browserCache.value.expiresAt

  if (hasFreshMaxAgeCache) {
    const snapshot: ResponseSnapshot = {
      status: 200,
      source: 'memory cache',
      body: browserCache.value?.body ?? server.value.body,
      requestHeaders,
      responseHeaders: []
    }

    pushLog({
      status: 200,
      source: 'memory cache',
      detail: 'served from memory cache'
    })
    response.value = snapshot
    return
  }

  if (cachePolicy.value !== 'no-store' && browserCache.value) {
    if (useEtag.value && browserCache.value.etag) {
      requestHeaders.push(`If-None-Match: ${browserCache.value.etag}`)
    }

    if (useLastModified.value && browserCache.value.lastModified) {
      requestHeaders.push(`If-Modified-Since: ${browserCache.value.lastModified}`)
    }
  }

  const canValidate = requestHeaders.length > 0
  const isUnchanged =
    canValidate &&
    ((!useEtag.value || browserCache.value?.etag === server.value.etag) &&
      (!useLastModified.value || browserCache.value?.lastModified === server.value.lastModified))

  if (isUnchanged) {
    if (useEtag.value) {
      responseHeaders.push(`ETag: ${server.value.etag}`)
    }
    if (useLastModified.value) {
      responseHeaders.push(`Last-Modified: ${server.value.lastModified}`)
    }

    pushLog({
      status: 304,
      source: 'cache validation',
      detail: 'from cache validation'
    })

    response.value = {
      status: 304,
      source: 'cache validation',
      body: browserCache.value?.body ?? server.value.body,
      requestHeaders,
      responseHeaders
    }
    return
  }

  if (useEtag.value) {
    responseHeaders.push(`ETag: ${server.value.etag}`)
  }
  if (useLastModified.value) {
    responseHeaders.push(`Last-Modified: ${server.value.lastModified}`)
  }

  if (cachePolicy.value === 'no-store') {
    browserCache.value = null
  } else {
    browserCache.value = {
      body: server.value.body,
      etag: useEtag.value ? server.value.etag : undefined,
      lastModified: useLastModified.value ? server.value.lastModified : undefined,
      expiresAt: cachePolicy.value === 'max-age' ? fakeNow + 60_000 : undefined
    }
  }

  pushLog({
    status: 200,
    source: 'network',
    detail: 'from network'
  })

  response.value = {
    status: 200,
    source: 'network',
    body: server.value.body,
    requestHeaders,
    responseHeaders
  }
}

function mutateServerData() {
  const nextVersion = server.value.version + 1
  server.value = createServerState(nextVersion)
}

function resetLab() {
  browserCache.value = null
  networkLog.value = []
  response.value = null
  fakeNow = Date.now()
  requestId = 0
  server.value = createServerState(1)
}

function pushLog(payload: Omit<NetworkEntry, 'id' | 'method' | 'path'>) {
  networkLog.value.unshift({
    id: ++requestId,
    method: 'GET',
    path: '/api/data',
    ...payload
  })

  if (networkLog.value.length > 12) {
    networkLog.value = networkLog.value.slice(0, 12)
  }
}
</script>

<template>
  <div class="min-h-screen bg-neutral-50 text-neutral-900 transition-colors dark:bg-neutral-950 dark:text-neutral-100">
    <div class="mx-auto max-w-7xl px-4 py-8 md:px-6">
      <h1 class="text-2xl font-semibold tracking-tight">HTTP / Caching Lab</h1>
      <p class="mt-2 text-sm text-neutral-600 dark:text-neutral-400">
        Симуляция поведения браузерного кеша: network, cache validation и memory cache.
      </p>

      <div class="mt-8 grid gap-6 lg:grid-cols-12">
        <section class="rounded-2xl border border-neutral-200 bg-white p-5 shadow-sm dark:border-neutral-800 dark:bg-neutral-900 lg:col-span-4">
          <h2 class="text-sm font-semibold uppercase tracking-[0.14em] text-neutral-500 dark:text-neutral-400">Cache settings</h2>

          <div class="mt-4 grid gap-3 text-sm">
            <label class="flex items-center gap-3 rounded-lg border border-neutral-300 bg-neutral-50 px-3 py-2 dark:border-neutral-700 dark:bg-neutral-950">
              <input
                v-model="cachePolicy"
                class="h-4 w-4 accent-neutral-900 dark:accent-neutral-100"
                type="radio"
                value="max-age"
              />
              <span>Cache-Control: max-age=60</span>
            </label>

            <label class="flex items-center gap-3 rounded-lg border border-neutral-300 bg-neutral-50 px-3 py-2 dark:border-neutral-700 dark:bg-neutral-950">
              <input
                v-model="cachePolicy"
                class="h-4 w-4 accent-neutral-900 dark:accent-neutral-100"
                type="radio"
                value="no-cache"
              />
              <span>Cache-Control: no-cache</span>
            </label>

            <label class="flex items-center gap-3 rounded-lg border border-neutral-300 bg-neutral-50 px-3 py-2 dark:border-neutral-700 dark:bg-neutral-950">
              <input
                v-model="cachePolicy"
                class="h-4 w-4 accent-neutral-900 dark:accent-neutral-100"
                type="radio"
                value="no-store"
              />
              <span>Cache-Control: no-store</span>
            </label>

            <label class="mt-3 flex items-center gap-3 rounded-lg border border-neutral-300 bg-neutral-50 px-3 py-2 dark:border-neutral-700 dark:bg-neutral-950">
              <input
                v-model="useEtag"
                class="h-4 w-4 accent-neutral-900 dark:accent-neutral-100"
                type="checkbox"
              />
              <span>ETag</span>
            </label>

            <label class="flex items-center gap-3 rounded-lg border border-neutral-300 bg-neutral-50 px-3 py-2 dark:border-neutral-700 dark:bg-neutral-950">
              <input
                v-model="useLastModified"
                class="h-4 w-4 accent-neutral-900 dark:accent-neutral-100"
                type="checkbox"
              />
              <span>Last-Modified</span>
            </label>
          </div>
        </section>

        <section class="rounded-2xl border border-neutral-200 bg-white p-5 shadow-sm dark:border-neutral-800 dark:bg-neutral-900 lg:col-span-4">
          <h2 class="text-sm font-semibold uppercase tracking-[0.14em] text-neutral-500 dark:text-neutral-400">Request panel</h2>

          <div class="mt-4 grid gap-3">
            <button
              class="rounded-xl border border-neutral-300 px-4 py-2 text-sm font-medium transition hover:border-neutral-900 hover:bg-neutral-100 dark:border-neutral-700 dark:hover:border-white dark:hover:bg-neutral-800"
              @click="sendRequest"
            >
              Send request
            </button>

            <button
              class="rounded-xl border border-neutral-300 px-4 py-2 text-sm font-medium transition hover:border-neutral-900 hover:bg-neutral-100 dark:border-neutral-700 dark:hover:border-white dark:hover:bg-neutral-800"
              @click="mutateServerData"
            >
              Mutate server data
            </button>

            <button
              class="rounded-xl border border-neutral-300 px-4 py-2 text-sm font-medium transition hover:border-neutral-900 hover:bg-neutral-100 dark:border-neutral-700 dark:hover:border-white dark:hover:bg-neutral-800"
              @click="resetLab"
            >
              Reset
            </button>
          </div>

          <div class="mt-4 rounded-lg border border-neutral-300 bg-neutral-50 p-3 text-xs text-neutral-700 dark:border-neutral-700 dark:bg-neutral-950 dark:text-neutral-300">
            <div>Current server version: v{{ server.version }}</div>
            <div class="mt-1">{{ policyHeader }}</div>
          </div>
        </section>

        <section class="rounded-2xl border border-neutral-200 bg-white p-5 shadow-sm dark:border-neutral-800 dark:bg-neutral-900 lg:col-span-4">
          <h2 class="text-sm font-semibold uppercase tracking-[0.14em] text-neutral-500 dark:text-neutral-400">Response</h2>

          <div v-if="response" class="mt-4 space-y-4 text-xs">
            <div class="rounded-lg border border-neutral-300 bg-neutral-50 p-3 dark:border-neutral-700 dark:bg-neutral-950">
              <div>status: {{ response.status }}</div>
              <div class="mt-1">source: {{ response.source }}</div>
            </div>

            <div class="rounded-lg border border-neutral-300 bg-neutral-50 p-3 dark:border-neutral-700 dark:bg-neutral-950">
              <div class="font-semibold text-neutral-800 dark:text-neutral-200">Request headers</div>
              <ul v-if="response.requestHeaders.length" class="mt-1 space-y-1 text-neutral-700 dark:text-neutral-300">
                <li v-for="header in response.requestHeaders" :key="header">{{ header }}</li>
              </ul>
              <div v-else class="mt-1 text-neutral-500 dark:text-neutral-400">(none)</div>
            </div>

            <div class="rounded-lg border border-neutral-300 bg-neutral-50 p-3 dark:border-neutral-700 dark:bg-neutral-950">
              <div class="font-semibold text-neutral-800 dark:text-neutral-200">Response headers</div>
              <ul v-if="response.responseHeaders.length" class="mt-1 space-y-1 text-neutral-700 dark:text-neutral-300">
                <li v-for="header in response.responseHeaders" :key="header">{{ header }}</li>
              </ul>
              <div v-else class="mt-1 text-neutral-500 dark:text-neutral-400">(none)</div>
            </div>

            <pre class="overflow-auto rounded-lg border border-neutral-300 bg-neutral-50 p-3 text-[11px] leading-relaxed text-neutral-700 dark:border-neutral-700 dark:bg-neutral-950 dark:text-neutral-300">{{ response.body }}</pre>
          </div>

          <p v-else class="mt-4 text-xs text-neutral-500 dark:text-neutral-400">Нажмите Send request, чтобы увидеть ответ.</p>
        </section>
      </div>

      <section class="mt-6 rounded-2xl border border-neutral-200 bg-white p-5 shadow-sm dark:border-neutral-800 dark:bg-neutral-900">
        <h2 class="text-sm font-semibold uppercase tracking-[0.14em] text-neutral-500 dark:text-neutral-400">Network log</h2>

        <ul class="mt-4 grid gap-2 text-sm">
          <li
            v-for="entry in networkLog"
            :key="entry.id"
            class="rounded-lg border border-neutral-300 bg-neutral-50 px-3 py-2 dark:border-neutral-700 dark:bg-neutral-950"
          >
            <div>{{ entry.method }} {{ entry.path }}</div>
            <div class="mt-1 text-neutral-700 dark:text-neutral-300">status: {{ entry.status }}</div>
            <div class="text-neutral-500 dark:text-neutral-400">{{ entry.detail }}</div>
          </li>
          <li v-if="networkLog.length === 0" class="text-neutral-500 dark:text-neutral-400">Лог пуст. Выполните первый запрос.</li>
        </ul>
      </section>
    </div>
  </div>
</template>
