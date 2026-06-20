<template>
  <div>
    <div class="flex items-center justify-between mb-3">
      <h3 class="text-sm font-bold text-slate-400">收藏夹 ({{ store.favorites.length }})</h3>
      <button @click="openAddModal" class="text-xs px-2 py-1 bg-cyan-600 hover:bg-cyan-500 rounded text-white">+ 新增收藏</button>
    </div>

    <div class="flex gap-2 mb-3">
      <input v-model="search" placeholder="搜索收藏..." class="flex-1 bg-slate-900 border border-slate-600 rounded px-2 py-1 text-xs focus:outline-none focus:border-cyan-500" />
      <select v-model="sortBy" class="bg-slate-900 border border-slate-600 rounded px-2 py-1 text-xs focus:outline-none focus:border-cyan-500">
        <option value="recent">最近使用</option>
        <option value="popular">使用次数</option>
        <option value="newest">最新创建</option>
      </select>
    </div>

    <div class="flex flex-wrap gap-1 mb-3" v-if="scenes.length > 0">
      <button @click="selectedScene = ''" :class="['text-xs px-2 py-0.5 rounded', selectedScene === '' ? 'bg-cyan-600 text-white' : 'bg-slate-700 text-slate-400 hover:bg-slate-600']">全部</button>
      <button v-for="scene in scenes" :key="scene" @click="selectedScene = scene" :class="['text-xs px-2 py-0.5 rounded', selectedScene === scene ? 'bg-cyan-600 text-white' : 'bg-slate-700 text-slate-400 hover:bg-slate-600']">{{ scene }}</button>
    </div>

    <div class="space-y-2 max-h-80 overflow-y-auto">
      <div v-if="filtered.length === 0" class="text-center text-slate-500 text-sm py-8">
        <div class="text-2xl mb-2">⭐</div>
        <div>暂无收藏的表达式</div>
        <div class="text-xs mt-1">点击上方"新增收藏"或在编辑器中收藏</div>
      </div>

      <div v-for="f in filtered" :key="f.id"
        :class="['cursor-pointer p-3 rounded-lg border transition-all', 'border-slate-700 bg-slate-900 hover:border-slate-500']">
        <div class="flex items-start justify-between">
          <div class="flex-1 min-w-0" @click="store.useFavorite(f.id)">
            <div class="flex items-center gap-2 flex-wrap">
              <span class="text-sm font-bold text-slate-200">{{ f.name }}</span>
              <span class="text-xs px-1.5 py-0.5 rounded bg-cyan-900/50 text-cyan-400">{{ f.scene }}</span>
              <span v-if="f.useCount > 0" class="text-xs text-slate-500">使用 {{ f.useCount }} 次</span>
            </div>
            <div class="text-xs text-slate-500 mt-1">{{ f.description }}</div>
            <div class="text-xs font-mono text-cyan-500 mt-1 truncate">{{ f.pattern }}</div>
            <div class="flex flex-wrap gap-1 mt-2">
              <span v-for="tag in f.tags" :key="tag" class="text-xs px-1.5 py-0.5 rounded bg-slate-700 text-slate-400">#{{ tag }}</span>
            </div>
            <div class="text-xs text-slate-600 mt-2" v-if="f.testString">
              <span class="text-slate-500">测试样例:</span> <span class="font-mono text-slate-400 truncate">{{ f.testString }}</span>
            </div>
            <div class="text-xs text-slate-600 mt-1">
              <span class="text-slate-500">最近使用:</span> {{ formatTime(f.lastUsedAt) }}
            </div>
          </div>
          <div class="flex gap-1 ml-2">
            <button @click.stop="openEditModal(f)" class="p-1 text-slate-500 hover:text-cyan-400" title="编辑">✏️</button>
            <button @click.stop="confirmDelete(f)" class="p-1 text-slate-500 hover:text-red-400" title="删除">🗑️</button>
          </div>
        </div>
      </div>
    </div>

    <div v-if="showModal" class="fixed inset-0 bg-black/50 flex items-center justify-center z-50" @click.self="closeModal">
      <div class="bg-slate-800 rounded-lg p-6 w-full max-w-md border border-slate-700 mx-4">
        <h3 class="text-lg font-bold text-slate-200 mb-4">{{ editingId ? '编辑收藏' : '新增收藏' }}</h3>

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
            <label class="block text-xs text-slate-400 mb-1">正则表达式 *</label>
            <input v-model="form.pattern" placeholder="输入正则表达式..." class="w-full bg-slate-900 border border-slate-600 rounded px-3 py-2 text-sm font-mono text-cyan-400 focus:outline-none focus:border-cyan-500" />
          </div>

          <div>
            <label class="block text-xs text-slate-400 mb-1">说明描述</label>
            <textarea v-model="form.description" placeholder="输入表达式说明..." rows="2" class="w-full bg-slate-900 border border-slate-600 rounded px-3 py-2 text-sm focus:outline-none focus:border-cyan-500 resize-none"></textarea>
          </div>

          <div>
            <label class="block text-xs text-slate-400 mb-1">标签 (用逗号分隔)</label>
            <input v-model="tagsInput" placeholder="例如: 邮箱, 验证, 常用" class="w-full bg-slate-900 border border-slate-600 rounded px-3 py-2 text-sm focus:outline-none focus:border-cyan-500" />
          </div>

          <div>
            <label class="block text-xs text-slate-400 mb-1">测试样例</label>
            <textarea v-model="form.testString" placeholder="输入测试字符串..." rows="2" class="w-full bg-slate-900 border border-slate-600 rounded px-3 py-2 text-sm font-mono focus:outline-none focus:border-cyan-500 resize-none"></textarea>
          </div>
        </div>

        <div class="flex justify-end gap-2 mt-6">
          <button @click="closeModal" class="px-4 py-2 bg-slate-700 hover:bg-slate-600 rounded text-sm">取消</button>
          <button @click="saveFavorite" :disabled="!canSave" class="px-4 py-2 bg-cyan-600 hover:bg-cyan-500 disabled:opacity-50 disabled:cursor-not-allowed rounded text-sm text-white">{{ editingId ? '保存修改' : '添加收藏' }}</button>
        </div>
      </div>
    </div>

    <div v-if="showDeleteConfirm" class="fixed inset-0 bg-black/50 flex items-center justify-center z-50" @click.self="showDeleteConfirm = false">
      <div class="bg-slate-800 rounded-lg p-6 w-full max-w-sm border border-slate-700 mx-4">
        <h3 class="text-lg font-bold text-slate-200 mb-2">确认删除</h3>
        <p class="text-sm text-slate-400 mb-4">确定要删除收藏 "{{ deleteTarget?.name }}" 吗？此操作不可撤销。</p>
        <div class="flex justify-end gap-2">
          <button @click="showDeleteConfirm = false" class="px-4 py-2 bg-slate-700 hover:bg-slate-600 rounded text-sm">取消</button>
          <button @click="doDelete" class="px-4 py-2 bg-red-600 hover:bg-red-500 rounded text-sm text-white">删除</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch } from 'vue'
import { useRegexStore } from '../store/regex'
import type { RegexFavorite } from '../types'

const store = useRegexStore()
const search = ref('')
const sortBy = ref<'recent' | 'popular' | 'newest'>('recent')
const selectedScene = ref('')
const showModal = ref(false)
const showDeleteConfirm = ref(false)
const editingId = ref<string | null>(null)
const deleteTarget = ref<RegexFavorite | null>(null)
const customScene = ref('')

const form = ref({
  name: '',
  pattern: '',
  description: '',
  testString: '',
  scene: ''
})

const tagsInput = ref('')

const scenes = computed(() => {
  const set = new Set(store.favorites.map(f => f.scene))
  return Array.from(set).filter(Boolean)
})

const filtered = computed(() => {
  let result = [...store.favorites]

  if (selectedScene.value) {
    result = result.filter(f => f.scene === selectedScene.value)
  }

  if (search.value) {
    const q = search.value.toLowerCase()
    result = result.filter(f =>
      f.name.toLowerCase().includes(q) ||
      f.description.toLowerCase().includes(q) ||
      f.pattern.toLowerCase().includes(q) ||
      f.tags.some(t => t.toLowerCase().includes(q))
    )
  }

  switch (sortBy.value) {
    case 'recent':
      result.sort((a, b) => b.lastUsedAt - a.lastUsedAt)
      break
    case 'popular':
      result.sort((a, b) => b.useCount - a.useCount)
      break
    case 'newest':
      result.sort((a, b) => b.createdAt - a.createdAt)
      break
  }

  return result
})

const canSave = computed(() => {
  return form.value.name.trim() && form.value.pattern.trim() && form.value.scene.trim()
})

watch(() => form.value.scene, (val) => {
  if (val !== '其他') {
    customScene.value = ''
  }
})

function formatTime(timestamp: number): string {
  const now = Date.now()
  const diff = now - timestamp
  const minutes = Math.floor(diff / 60000)
  const hours = Math.floor(diff / 3600000)
  const days = Math.floor(diff / 86400000)

  if (minutes < 1) return '刚刚'
  if (minutes < 60) return `${minutes} 分钟前`
  if (hours < 24) return `${hours} 小时前`
  if (days < 7) return `${days} 天前`
  return new Date(timestamp).toLocaleDateString('zh-CN')
}

function openAddModal() {
  editingId.value = null
  form.value = {
    name: '',
    pattern: store.pattern,
    description: '',
    testString: store.testString,
    scene: ''
  }
  tagsInput.value = ''
  customScene.value = ''
  showModal.value = true
}

function openEditModal(favorite: RegexFavorite) {
  editingId.value = favorite.id
  form.value = {
    name: favorite.name,
    pattern: favorite.pattern,
    description: favorite.description,
    testString: favorite.testString,
    scene: favorite.scene
  }
  tagsInput.value = favorite.tags.join(', ')
  customScene.value = ''
  showModal.value = true
}

function closeModal() {
  showModal.value = false
  editingId.value = null
}

function saveFavorite() {
  if (!canSave.value) return

  const scene = form.value.scene === '其他' && customScene.value.trim() ? customScene.value.trim() : form.value.scene
  const tags = tagsInput.value.split(',').map(t => t.trim()).filter(Boolean)

  if (editingId.value) {
    store.updateFavorite(editingId.value, {
      name: form.value.name.trim(),
      pattern: form.value.pattern.trim(),
      description: form.value.description.trim(),
      testString: form.value.testString.trim(),
      scene,
      tags
    })
  } else {
    store.addFavorite({
      name: form.value.name.trim(),
      pattern: form.value.pattern.trim(),
      description: form.value.description.trim(),
      testString: form.value.testString.trim(),
      scene,
      tags
    })
  }

  closeModal()
}

function confirmDelete(favorite: RegexFavorite) {
  deleteTarget.value = favorite
  showDeleteConfirm.value = true
}

function doDelete() {
  if (deleteTarget.value) {
    store.removeFavorite(deleteTarget.value.id)
  }
  showDeleteConfirm.value = false
  deleteTarget.value = null
}
</script>
