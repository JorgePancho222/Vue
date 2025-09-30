<template>
  <h1>Mi app de tareas</h1>
  <!-- Aquí tu lista de tareas -->
</template>

<script setup>
import { ref, computed, watch, nextTick } from 'vue'

const STORAGE_KEY = 'tasks'
const tasks = ref([])
const newTitle = ref('')
const newTag = ref('')
const query = ref('')
const filter = ref('all')
const editing = ref(null)
const editTitle = ref('')
const editInput = ref(null)

try {
  const data = JSON.parse(localStorage.getItem('tasks'))
  if (Array.isArray(data)) tasks.value = data
} catch (e) {
  console.warn('No se pudo cargar localStorage', e)
  tasks.value = []
}

// persist whenever tasks change
watch(tasks, (v) => {
try { localStorage.setItem(STORAGE_KEY, JSON.stringify(v)) } catch (e) { console.warn(e) }
}, { deep: true })


// helpers
const uid = () => Date.now().toString(36) + Math.random().toString(36).slice(2,7)


function addTask() {
const title = newTitle.value.trim()
if (!title) return
tasks.value.unshift({ id: uid(), title, tag: newTag.value.trim() || null, done: false, createdAt: Date.now() })
newTitle.value = ''
newTag.value = ''
}


function removeTask(id) {
tasks.value = tasks.value.filter(t => t.id !== id)
}


function startEdit(task) {
editing.value = task.id
editTitle.value = task.title
nextTick(() => editInput.value && editInput.value.focus())
}


function finishEdit(task) {
const t = tasks.value.find(x => x.id === task.id)
if (!t) return
t.title = editTitle.value.trim() || t.title
editing.value = null
editTitle.value = ''
}


function cancelEdit() {
editing.value = null
editTitle.value = ''
}


function clearCompleted() {
tasks.value = tasks.value.filter(t => !t.done)
}


function persist() {
// empty: watch will persist, but expose a method for checkbox change handlers
}


// computed
const filtered = computed(() => {
const q = query.value.trim().toLowerCase()
return tasks.value.filter(t => {
if (filter.value === 'active' && t.done) return false
if (filter.value === 'done' && !t.done) return false
if (!q) return true
return t.title.toLowerCase().includes(q) || (t.tag && t.tag.toLowerCase().includes(q))
})
})


const remaining = computed(() => tasks.value.filter(t => !t.done).length)
const hasCompleted = computed(() => tasks.value.some(t => t.done))
</script>


<style scoped>
:root{--bg:#0f1724;--card:#0b1220;--muted:#9aa4b2;--accent:#6ee7b7}
*{box-sizing:border-box}
.app{max-width:900px;margin:24px auto;padding:20px;border-radius:12px;background:linear-gradient(180deg,#0b1220, #0f1724);color:#e6eef6;font-family:Inter, ui-sans-serif, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial}
.header h1{margin:0;font-size:1.6rem}
.lead{margin:6px 0 16px;color:var(--muted)}
.controls{display:grid;gap:12px}
.add-form{display:flex;gap:8px}
.add-form input{flex:1;padding:8px 10px;border-radius:8px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:inherit}
.add-form button{padding:8px 12px;border-radius:8px;border:none;background:var(--accent);color:#022;cursor:pointer}
.filters{display:flex;gap:12px;align-items:center;flex-wrap:wrap}
.filter-buttons button{margin-right:6px;padding:6px 8px;border-radius:8px;border:none;background:transparent;color:var(--muted);cursor:pointer}
.filter-buttons button.active{background:rgba(255,255,255,0.06);color:inherit}
.counts{margin-left:auto;color:var(--muted);display:flex;gap:8px;align-items:center}
.counts button{padding:6px 8px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:var(--muted);cursor:pointer}
.list ul{list-style:none;padding:0;margin:16px 0 0}
.list li{background:rgba(255,255,255,0.02);padding:10px;border-radius:10px;margin-bottom:8px;display:flex;align-items:center;justify-content:space-between}
.task-row{display:flex;align-items:center;gap:12px;width:100%}
.task-row input[type='checkbox']{width:18px;height:18px}
.meta{flex:1;display:flex;flex-direction:column}
.title{font-weight:600}
.title[tabindex]{outline:none}
.tag{font-size:.85rem;color:var(--muted);margin-top:6px}
.actions{display:flex;gap:8px}
.actions button{background:transparent;border:none;cursor:pointer}
.done .title{text-decoration:line-through;color:var(--muted)}
.edit-form{display:flex;gap:8px;margin-top:8px}
.edit-form input{flex:1;padding:6px;border-radius:8px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:inherit}
.footer{margin-top:20px;color:var(--muted);text-align:center}
.empty{padding:36px;text-align:center;color:var(--muted)}
@media (max-width:600px){.add-form{flex-direction:column}.counts{margin-left:0}}
</style>q
