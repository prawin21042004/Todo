<script setup>
import { ref, computed, onMounted } from "vue";

const API = "http://127.0.0.1:8001/todos/";
const PAGE_SIZE = 10;

const todos = ref([]);
const page = ref(0);
const loading = ref(false);
const saving = ref(false);
const error = ref("");

const form = ref({ title: "", description: "" });

const editingId = ref(null);
const editForm = ref({ title: "", description: "" });
const confirmingId = ref(null);

const hasPrev = computed(() => page.value > 0);
// The API returns no total, so a full page means there may be more.
const hasNext = computed(() => todos.value.length === PAGE_SIZE);
const canAdd = computed(() => form.value.title.trim().length > 0 && !saving.value);

let errorTimer;
function showError(message) {
  error.value = message;
  clearTimeout(errorTimer);
  errorTimer = setTimeout(() => (error.value = ""), 5000);
}

async function request(url, options = {}) {
  const res = await fetch(url, {
    headers: { "Content-Type": "application/json" },
    ...options,
  });
  if (!res.ok) throw new Error(`Request failed (${res.status})`);
  const data = await res.json();
  if (data && data.error) throw new Error(data.error);
  return data;
}

async function loadTodos() {
  loading.value = true;
  try {
    const skip = page.value * PAGE_SIZE;
    todos.value = await request(`${API}?skip=${skip}&limit=${PAGE_SIZE}`);
    // Step back if the current page emptied out (e.g. after deleting its last item).
    if (todos.value.length === 0 && page.value > 0) {
      page.value--;
      return loadTodos();
    }
  } catch (e) {
    showError("Couldn't load your todos. Check that the API is running on port 8000.");
  } finally {
    loading.value = false;
  }
}

async function addTodo() {
  if (!canAdd.value) return;
  saving.value = true;
  try {
    await request(API, {
      method: "POST",
      body: JSON.stringify({
        title: form.value.title.trim(),
        description: form.value.description.trim(),
      }),
    });
    form.value = { title: "", description: "" };
    await loadTodos();
  } catch (e) {
    showError("Couldn't add the todo. Try again.");
  } finally {
    saving.value = false;
  }
}

function startEdit(todo) {
  confirmingId.value = null;
  editingId.value = todo.id;
  editForm.value = { title: todo.title, description: todo.description || "" };
}

function cancelEdit() {
  editingId.value = null;
}

async function saveEdit(todo) {
  if (!editForm.value.title.trim()) return;
  try {
    const updated = await request(`${API}${todo.id}`, {
      method: "PUT",
      body: JSON.stringify({
        title: editForm.value.title.trim(),
        description: editForm.value.description.trim(),
      }),
    });
    const i = todos.value.findIndex((t) => t.id === todo.id);
    if (i !== -1) todos.value[i] = updated;
    editingId.value = null;
  } catch (e) {
    showError("Couldn't save your changes. Try again.");
  }
}

async function removeTodo(todo) {
  try {
    await request(`${API}${todo.id}`, { method: "DELETE" });
    confirmingId.value = null;
    await loadTodos();
  } catch (e) {
    showError("Couldn't delete the todo. Try again.");
  }
}

function goTo(delta) {
  page.value += delta;
  loadTodos();
}

onMounted(loadTodos);
</script>

<template>
  <div class="app">
    <header class="masthead">
      <h1>Todos</h1>
      <p class="sub">Write it down, get it done.</p>
    </header>

    <main class="layout">
      <!-- Composer -->
      <section class="composer" aria-label="Add a todo">
        <h2>New todo</h2>
        <label for="title">Title</label>
        <input
          id="title"
          v-model="form.title"
          type="text"
          placeholder="What needs doing?"
          maxlength="120"
          @keydown.enter="addTodo"
        />
        <label for="desc">Description</label>
        <textarea
          id="desc"
          v-model="form.description"
          rows="4"
          placeholder="Add details (optional)"
        ></textarea>
        <button class="btn primary" :disabled="!canAdd" @click="addTodo">
          {{ saving ? "Adding…" : "Add todo" }}
        </button>
      </section>

      <!-- List -->
      <section class="list" aria-label="Your todos">
        <div v-if="loading && !todos.length" class="skeletons" aria-busy="true">
          <div v-for="n in 3" :key="n" class="skeleton"></div>
        </div>

        <div v-else-if="!todos.length" class="empty">
          <h2>Nothing on your list</h2>
          <p>Add your first todo using the form.</p>
        </div>

        <ul v-else class="items" :class="{ dim: loading }">
          <li v-for="todo in todos" :key="todo.id" class="item">
            <!-- Edit mode -->
            <form
              v-if="editingId === todo.id"
              class="edit"
              @submit.prevent="saveEdit(todo)"
            >
              <input
                v-model="editForm.title"
                type="text"
                aria-label="Title"
                maxlength="120"
                autofocus
              />
              <textarea
                v-model="editForm.description"
                rows="3"
                aria-label="Description"
              ></textarea>
              <div class="actions">
                <button type="submit" class="btn primary small" :disabled="!editForm.title.trim()">
                  Save changes
                </button>
                <button type="button" class="btn ghost small" @click="cancelEdit">
                  Cancel
                </button>
              </div>
            </form>

            <!-- View mode -->
            <template v-else>
              <div class="body">
                <h3>{{ todo.title }}</h3>
                <p v-if="todo.description">{{ todo.description }}</p>
              </div>
              <div class="actions">
                <template v-if="confirmingId === todo.id">
                  <span class="confirm-text">Delete this todo?</span>
                  <button class="btn danger small" @click="removeTodo(todo)">Delete</button>
                  <button class="btn ghost small" @click="confirmingId = null">Keep</button>
                </template>
                <template v-else>
                  <button class="btn ghost small" @click="startEdit(todo)">Edit</button>
                  <button class="btn ghost small" @click="confirmingId = todo.id">Delete</button>
                </template>
              </div>
            </template>
          </li>
        </ul>

        <nav v-if="hasPrev || hasNext" class="pager" aria-label="Pagination">
          <button class="btn ghost small" :disabled="!hasPrev || loading" @click="goTo(-1)">
            Previous
          </button>
          <span>Page {{ page + 1 }}</span>
          <button class="btn ghost small" :disabled="!hasNext || loading" @click="goTo(1)">
            Next
          </button>
        </nav>
      </section>
    </main>

    <Transition name="toast">
      <div v-if="error" class="toast" role="alert">{{ error }}</div>
    </Transition>
  </div>
</template>

<style>
@import url("https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,700&family=DM+Sans:wght@400;500;600&display=swap");

:root {
  --bg: #e9eee9;
  --surface: #f8faf7;
  --ink: #1b2a24;
  --muted: #5d6c65;
  --line: #cdd7d0;
  --accent: #0e6b5c;
  --accent-ink: #ffffff;
  --accent-soft: #d3e8e0;
  --danger: #b3382c;
  --focus: #1f8f7c;
  --display: "Bricolage Grotesque", "Segoe UI", sans-serif;
  --text: "DM Sans", system-ui, sans-serif;
  color-scheme: light;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #121a17;
    --surface: #1a2420;
    --ink: #e6efe9;
    --muted: #93a49b;
    --line: #2c3a34;
    --accent: #4fc3a8;
    --accent-ink: #0d1a15;
    --accent-soft: #1f3a32;
    --danger: #ef8a7e;
    --focus: #6fd9c0;
    color-scheme: dark;
  }
}

* { box-sizing: border-box; }

body {
  margin: 0;
  background: var(--bg);
  color: var(--ink);
  font-family: var(--text);
  line-height: 1.5;
}

.app {
  max-width: 1040px;
  margin: 0 auto;
  padding: 56px 24px 80px;
}

.masthead { margin-bottom: 40px; }
.masthead h1 {
  font-family: var(--display);
  font-weight: 700;
  font-size: clamp(3rem, 9vw, 5.5rem);
  line-height: 0.95;
  letter-spacing: -0.03em;
  margin: 0;
}
.sub { color: var(--muted); margin: 12px 0 0; font-size: 1.05rem; }

.layout {
  display: grid;
  grid-template-columns: 320px 1fr;
  gap: 32px;
  align-items: start;
}

/* Composer */
.composer {
  position: sticky;
  top: 24px;
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 14px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.composer h2 {
  font-family: var(--display);
  font-size: 1.35rem;
  margin: 0 0 8px;
}
label { font-size: 0.85rem; font-weight: 600; color: var(--muted); margin-top: 6px; }

input, textarea {
  width: 100%;
  font: inherit;
  color: var(--ink);
  background: var(--bg);
  border: 1px solid var(--line);
  border-radius: 8px;
  padding: 10px 12px;
  resize: vertical;
}
input::placeholder, textarea::placeholder { color: var(--muted); opacity: 0.8; }
input:focus-visible, textarea:focus-visible, .btn:focus-visible {
  outline: 2px solid var(--focus);
  outline-offset: 2px;
}

/* Buttons */
.btn {
  font: inherit;
  font-weight: 600;
  border: 1px solid transparent;
  border-radius: 8px;
  padding: 11px 16px;
  cursor: pointer;
  transition: background 0.15s, border-color 0.15s, opacity 0.15s;
}
.btn:disabled { opacity: 0.45; cursor: not-allowed; }
.btn.primary { background: var(--accent); color: var(--accent-ink); margin-top: 10px; }
.btn.primary:not(:disabled):hover { filter: brightness(1.08); }
.btn.ghost { background: transparent; color: var(--ink); border-color: var(--line); }
.btn.ghost:not(:disabled):hover { background: var(--accent-soft); border-color: var(--accent); }
.btn.danger { background: var(--danger); color: var(--surface); }
.btn.small { padding: 6px 12px; font-size: 0.875rem; margin-top: 0; }

/* List */
.items { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; gap: 12px; transition: opacity 0.15s; }
.items.dim { opacity: 0.55; }

.item {
  background: var(--surface);
  border: 1px solid var(--line);
  border-left: 4px solid var(--accent);
  border-radius: 12px;
  padding: 18px 20px;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 16px;
}
.body { min-width: 0; }
.item h3 {
  font-family: var(--display);
  font-size: 1.2rem;
  margin: 0;
  overflow-wrap: anywhere;
}
.item p { margin: 6px 0 0; color: var(--muted); max-width: 62ch; overflow-wrap: anywhere; white-space: pre-line; }

.actions { display: flex; align-items: center; gap: 8px; flex-shrink: 0; flex-wrap: wrap; }
.confirm-text { font-size: 0.875rem; color: var(--muted); }

.edit { width: 100%; display: flex; flex-direction: column; gap: 10px; }
.edit .actions { justify-content: flex-start; }

/* States */
.empty {
  border: 2px dashed var(--line);
  border-radius: 14px;
  padding: 48px 24px;
  text-align: center;
}
.empty h2 { font-family: var(--display); margin: 0 0 6px; }
.empty p { margin: 0; color: var(--muted); }

.skeletons { display: flex; flex-direction: column; gap: 12px; }
.skeleton {
  height: 84px;
  border-radius: 12px;
  background: linear-gradient(90deg, var(--surface), var(--accent-soft), var(--surface));
  background-size: 200% 100%;
  animation: shimmer 1.4s linear infinite;
}
@keyframes shimmer { to { background-position: -200% 0; } }

.pager {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 16px;
  margin-top: 24px;
  color: var(--muted);
  font-size: 0.9rem;
}

/* Toast */
.toast {
  position: fixed;
  bottom: 24px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--danger);
  color: var(--surface);
  padding: 12px 18px;
  border-radius: 10px;
  font-weight: 500;
  max-width: calc(100vw - 32px);
}
.toast-enter-active, .toast-leave-active { transition: opacity 0.2s, transform 0.2s; }
.toast-enter-from, .toast-leave-to { opacity: 0; transform: translate(-50%, 12px); }

/* Responsive */
@media (max-width: 820px) {
  .layout { grid-template-columns: 1fr; }
  .composer { position: static; }
  .item { flex-direction: column; }
}

@media (prefers-reduced-motion: reduce) {
  .skeleton { animation: none; }
  .toast-enter-active, .toast-leave-active { transition: none; }
}
</style>