<template>
  <div class="bg-slate-800 rounded-lg p-4 border border-slate-700">
    <div class="flex items-center justify-between mb-3">
      <h3 class="text-sm font-bold text-slate-400">正则表达式输入</h3>
      <button @click="toggleFavorite" :class="['text-xs px-2 py-1 rounded transition-colors', isFavorited ? 'bg-yellow-600 hover:bg-yellow-500 text-white' : 'bg-slate-700 hover:bg-slate-600 text-slate-300']">
        {{ isFavorited ? '⭐ 已收藏' : '☆ 收藏' }}
      </button>
    </div>
    <div class="relative">
      <span class="absolute left-3 top-2 text-cyan-500 font-bold text-lg">/</span>
      <input
        v-model="localPattern"
        @input="onInput"
        @keyup.enter="execute"
        type="text"
        placeholder="输入正则表达式..."
        class="w-full bg-slate-900 border border-slate-600 rounded-lg pl-8 pr-12 py-2 text-cyan-400 font-mono text-sm focus:outline-none focus:border-cyan-500"
      />
      <span class="absolute right-3 top-2 text-cyan-500 font-bold text-lg">/g</span>
    </div>
    <div v-if="store.error" class="mt-2 text-red-400 text-sm">⚠ {{ store.error }}</div>
    <textarea
      v-model="localTestString"
      @input="onTestInput"
      placeholder="输入测试字符串..."
      rows="3"
      class="w-full mt-3 bg-slate-900 border border-slate-600 rounded-lg px-3 py-2 text-slate-200 font-mono text-sm focus:outline-none focus:border-cyan-500 resize-none"
    ></textarea>
    <button @click="execute" class="w-full mt-3 px-4 py-2 bg-cyan-600 hover:bg-cyan-500 rounded-lg text-white font-bold text-sm">执行匹配</button>
  </div>

  <div v-if="showQuickAdd" class="fixed inset-0 bg-black/50 flex items-center justify-center z-50" @click.self="showQuickAdd = false">
    <div class="bg-slate-800 rounded-lg p-6 w-full max-w-md border border-slate-700 mx-4">
      <h3 class="text-lg font-bold text-slate-200 mb-4">收藏当前表达式</h3>
      <div class="space-y-3">
        <div>
          <label class="block text-xs text-slate-400 mb-1">名称 *</label>
          <input v-model="form.name" placeholder="输入表达式名称..." class="w-full bg-slate-900 border border-slate-600 rounded px-3 py-2 text-sm focus:outline-none focus:border-cyan-500" />
        </div>
        <div>
          <label class="block text-xs text-slate-400 mb-1">场景分类 *</label>
          <div class="flex gap-2">
            <select v-model="form.scene" class="flex-1 bg-slate-900 border border-slate-600 rounded px-3 py-2 text-sm focus:outline-none focus:border-cyan-500">
              <option value="">选择场景...</option>
              <option value="数据验证">数据验证</option>
              <option value="文本提取">文本提取</option>
              <option value="格式校验">格式校验</option>
              <option value="前端开发">前端开发</option>
              <option value="后端开发">后端开发</option>
              <option value="日志分析">日志分析</option>
              <option value="其他">其他</option>
            </select>
            <input v-if="form.scene === '其他'" v-model="customScene" placeholder="自定义场景" class="flex-1 bg-slate-900 border border-slate-600 rounded px-3 py-2 text-sm focus:outline-none focus:border-cyan-500" />
          </div>
        </div>
        <div>
          <label class="block text-xs text-slate-400 mb-1">说明描述</label>
          <textarea v-model="form.description" placeholder="输入表达式说明..." rows="2" class="w-full bg-slate-900 border border-slate-600 rounded px-3 py-2 text-sm focus:outline-none focus:border-cyan-500 resize-none"></textarea>
        </div>
        <div>
          <label class="block text-xs text-slate-400 mb-1">标签 (用逗号分隔)</label>
          <input v-model="tagsInput" placeholder="例如: 邮箱, 验证, 常用" class="w-full bg-slate-900 border border-slate-600 rounded px-3 py-2 text-sm focus:outline-none focus:border-cyan-500" />
        </div>
      </div>
      <div class="flex justify-end gap-2 mt-6">
        <button @click="showQuickAdd = false" class="px-4 py-2 bg-slate-700 hover:bg-slate-600 rounded text-sm">取消</button>
        <button @click="saveFavorite" :disabled="!canSave" class="px-4 py-2 bg-cyan-600 hover:bg-cyan-500 disabled:opacity-50 disabled:cursor-not-allowed rounded text-sm text-white">添加收藏</button>
      </div>
    </div>
  </div>

  <div v-if="showRemoveConfirm" class="fixed inset-0 bg-black/50 flex items-center justify-center z-50" @click.self="showRemoveConfirm = false">
    <div class="bg-slate-800 rounded-lg p-6 w-full max-w-sm border border-slate-700 mx-4">
      <h3 class="text-lg font-bold text-slate-200 mb-2">取消收藏</h3>
      <p class="text-sm text-slate-400 mb-4">确定要取消收藏该表达式吗？</p>
      <div class="flex justify-end gap-2">
        <button @click="showRemoveConfirm = false" class="px-4 py-2 bg-slate-700 hover:bg-slate-600 rounded text-sm">取消</button>
        <button @click="doRemoveFavorite" class="px-4 py-2 bg-red-600 hover:bg-red-500 rounded text-sm text-white">取消收藏</button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch } from 'vue'
import { useRegexStore } from '../store/regex'

const store = useRegexStore()
const localPattern = ref(store.pattern)
const localTestString = ref(store.testString)
const showQuickAdd = ref(false)
const showRemoveConfirm = ref(false)
const customScene = ref('')

const form = ref({
  name: '',
  description: '',
  scene: ''
})
const tagsInput = ref('')

const isFavorited = computed(() => store.isFavorite(localPattern.value))

const canSave = computed(() => {
  return form.value.name.trim() && form.value.scene.trim() && localPattern.value.trim()
})

watch(() => form.value.scene, (val) => {
  if (val !== '其他') {
    customScene.value = ''
  }
})

let debounceTimer: ReturnType<typeof setTimeout>
function onInput() {
  clearTimeout(debounceTimer)
  debounceTimer = setTimeout(() => { store.setPattern(localPattern.value) }, 300)
}
function onTestInput() {
  clearTimeout(debounceTimer)
  debounceTimer = setTimeout(() => { store.setTestString(localTestString.value) }, 300)
}
function execute() {
  store.setPattern(localPattern.value)
  store.setTestString(localTestString.value)
  store.execute()
}

function toggleFavorite() {
  if (!localPattern.value.trim()) return

  if (isFavorited.value) {
    showRemoveConfirm.value = true
  } else {
    form.value = { name: '', description: '', scene: '' }
    tagsInput.value = ''
    customScene.value = ''
    showQuickAdd.value = true
  }
}

function saveFavorite() {
  if (!canSave.value) return

  const scene = form.value.scene === '其他' && customScene.value.trim() ? customScene.value.trim() : form.value.scene
  const tags = tagsInput.value.split(',').map(t => t.trim()).filter(Boolean)

  store.addFavorite({
    name: form.value.name.trim(),
    pattern: localPattern.value.trim(),
    description: form.value.description.trim(),
    testString: localTestString.value.trim(),
    scene,
    tags
  })

  showQuickAdd.value = false
}

function doRemoveFavorite() {
  const favorite = store.getFavoriteByPattern(localPattern.value)
  if (favorite) {
    store.removeFavorite(favorite.id)
  }
  showRemoveConfirm.value = false
}
</script>
