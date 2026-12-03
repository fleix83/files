<template>
  <div class="file-list">
    <h3>Dateien</h3>
    <p v-if="!files.length" class="empty">Noch keine Dateien hochgeladen.</p>
    <template v-else>
      <div class="selection-bar" :class="{ active: selected.size }">
        <label class="select-all">
          <input
            type="checkbox"
            :checked="allSelected"
            :indeterminate="selected.size > 0 && !allSelected"
            @change="toggleAll"
          />
          {{ selected.size ? selected.size + ' ausgewählt' : 'Alle auswählen' }}
        </label>
        <div v-if="selected.size" class="selection-actions">
          <button class="btn btn-primary btn-sm" :disabled="downloading" @click="downloadSelected">
            {{ downloading ? `Lädt ${downloadProgress}…` : selected.size > 1 ? `Download (${selected.size})` : 'Download' }}
          </button>
          <button class="btn btn-secondary btn-sm" @click="clearSelection">Auswahl aufheben</button>
        </div>
      </div>
      <p v-if="error" class="selection-error">{{ error }}</p>
      <table>
        <thead>
          <tr>
            <th class="checkbox-cell"></th>
            <th class="thumb-cell"></th>
            <th>Dateiname</th>
            <th>Grösse</th>
            <th>Hochgeladen</th>
            <th></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(file, index) in files" :key="file.name" :class="{ selected: selected.has(file.name) }">
            <td class="checkbox-cell">
              <input
                type="checkbox"
                :checked="selected.has(file.name)"
                @click="onCheckboxClick($event, index)"
              />
            </td>
            <td class="thumb-cell">
              <img
                v-if="isImage(file.name) && !broken.has(file.name)"
                class="thumb"
                :src="fileUrl(sessionId, file.name)"
                :alt="file.name"
                loading="lazy"
                @error="broken.add(file.name)"
              />
              <span v-else class="thumb thumb-placeholder">{{ extOf(file.name) }}</span>
            </td>
            <td class="filename">{{ file.name }}</td>
            <td class="size">{{ formatSize(file.size) }}</td>
            <td class="date">{{ formatDate(file.uploadedAt) }}</td>
            <td class="actions">
              <button class="btn btn-secondary btn-sm" @click="download(file.name)">Download</button>
              <button class="btn btn-danger btn-sm" @click="remove(file.name)">Löschen</button>
            </td>
          </tr>
        </tbody>
      </table>
    </template>
  </div>
</template>

<script setup>
import { ref, reactive, watch } from 'vue';
import { useSession } from '../composables/useSession.js';

const props = defineProps({ files: Array, sessionId: String });
const emit = defineEmits(['deleted']);
const { downloadFile, deleteFile, fileUrl, pickSaveTarget, pickSaveFolder } = useSession();

const broken = reactive(new Set());
const IMAGE_EXT = /\.(jpe?g|png|gif|webp|bmp|svg|avif)$/i;
const isImage = (name) => IMAGE_EXT.test(name);
const extOf = (name) => (name.includes('.') ? name.split('.').pop().slice(0, 4).toUpperCase() : 'FILE');

const selected = ref(new Set());
const allSelected = ref(false);
const downloading = ref(false);
const downloadProgress = ref('');
const error = ref('');
let lastClickedIndex = null;

watch(
  () => props.files,
  (files) => {
    // Drop selections for files that no longer exist (deleted or refreshed list)
    const names = new Set(files.map((f) => f.name));
    const next = new Set([...selected.value].filter((n) => names.has(n)));
    if (next.size !== selected.value.size) selected.value = next;
    allSelected.value = files.length > 0 && next.size === files.length;
    if (lastClickedIndex !== null && lastClickedIndex >= files.length) lastClickedIndex = null;
  }
);

function setSelected(next) {
  selected.value = next;
  allSelected.value = props.files.length > 0 && next.size === props.files.length;
}

function onCheckboxClick(event, index) {
  const next = new Set(selected.value);
  const checked = event.target.checked;
  if (event.shiftKey && lastClickedIndex !== null) {
    const [from, to] = [Math.min(lastClickedIndex, index), Math.max(lastClickedIndex, index)];
    for (let i = from; i <= to; i++) {
      const name = props.files[i].name;
      if (checked) next.add(name);
      else next.delete(name);
    }
  } else {
    const name = props.files[index].name;
    if (checked) next.add(name);
    else next.delete(name);
  }
  lastClickedIndex = index;
  setSelected(next);
}

function toggleAll(event) {
  setSelected(event.target.checked ? new Set(props.files.map((f) => f.name)) : new Set());
  lastClickedIndex = null;
}

function clearSelection() {
  setSelected(new Set());
  lastClickedIndex = null;
}

async function downloadSelected() {
  // Keep list order rather than click order
  const names = props.files.map((f) => f.name).filter((n) => selected.value.has(n));
  if (!names.length) return;
  error.value = '';
  try {
    // Must be called straight from the click so the browser allows the dialog
    const target = names.length === 1 ? await pickSaveTarget(names[0]) : await pickSaveFolder();
    downloading.value = true;
    for (let i = 0; i < names.length; i++) {
      downloadProgress.value = `${i + 1}/${names.length}`;
      await downloadFile(props.sessionId, names[i], target);
      // Brief pause so each download registers separately in the browser
      if (!target && i < names.length - 1) await new Promise((r) => setTimeout(r, 400));
    }
  } catch (e) {
    if (e?.name !== 'AbortError') error.value = 'Download fehlgeschlagen. Bitte erneut versuchen.';
  } finally {
    downloading.value = false;
    downloadProgress.value = '';
  }
}

async function download(filename) {
  error.value = '';
  try {
    const target = await pickSaveTarget(filename);
    await downloadFile(props.sessionId, filename, target);
  } catch (e) {
    if (e?.name !== 'AbortError') error.value = 'Download fehlgeschlagen. Bitte erneut versuchen.';
  }
}

async function remove(filename) {
  try {
    await deleteFile(props.sessionId, filename);
    emit('deleted');
  } catch {
    // ignore
  }
}

function formatSize(bytes) {
  if (bytes < 1024) return bytes + ' B';
  if (bytes < 1024 * 1024) return (bytes / 1024).toFixed(1) + ' KB';
  return (bytes / (1024 * 1024)).toFixed(1) + ' MB';
}

function formatDate(iso) {
  const d = new Date(iso);
  return d.toLocaleString('de-CH', {
    day: '2-digit',
    month: '2-digit',
    year: 'numeric',
    hour: '2-digit',
    minute: '2-digit',
  });
}
</script>

<style scoped>
.file-list h3 {
  font-size: 1rem;
  margin-bottom: 0.75rem;
}

.empty {
  color: #9ca3af;
  font-size: 0.875rem;
}

.selection-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  flex-wrap: wrap;
  padding: 0.375rem 0.5rem;
  margin-bottom: 0.5rem;
  border-radius: 6px;
  font-size: 0.875rem;
  color: #374151;
}

.selection-bar.active {
  background: #eff6ff;
}

.select-all {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
  user-select: none;
}

.selection-actions {
  display: flex;
  gap: 0.375rem;
}

.selection-error {
  color: #dc2626;
  font-size: 0.8125rem;
  margin-bottom: 0.5rem;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.875rem;
}

thead th {
  text-align: left;
  padding: 0.5rem 0.5rem;
  border-bottom: 2px solid #e5e7eb;
  font-weight: 600;
  color: #6b7280;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

tbody td {
  padding: 0.5rem 0.5rem;
  border-bottom: 1px solid #f3f4f6;
  vertical-align: middle;
}

tbody tr.selected {
  background: #eff6ff;
}

.checkbox-cell {
  width: 1.5rem;
  padding-right: 0;
}

.checkbox-cell input,
.select-all input {
  accent-color: #729cd8;
  width: 1rem;
  height: 1rem;
  cursor: pointer;
}

.thumb-cell {
  width: 48px;
  padding-right: 0;
}

.thumb {
  display: block;
  width: 44px;
  height: 44px;
  object-fit: cover;
  border-radius: 6px;
  background: #f3f4f6;
}

.thumb-placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.625rem;
  font-weight: 600;
  color: #9ca3af;
}

.filename {
  overflow-wrap: anywhere;
  max-width: 200px;
}

.size,
.date {
  white-space: nowrap;
  color: #6b7280;
}

.actions {
  white-space: nowrap;
  text-align: right;
  display: flex;
  gap: 0.375rem;
  justify-content: flex-end;
}

@media (max-width: 600px) {
  thead {
    display: none;
  }

  /* Grid per row: name on line 1, size + date on line 2, buttons on line 3 */
  tbody tr {
    display: grid;
    grid-template-columns: auto 44px auto 1fr;
    grid-template-areas:
      'check thumb name name'
      'check thumb size date'
      'actions actions actions actions';
    column-gap: 0.75rem;
    row-gap: 0.125rem;
    padding: 0.75rem 0;
    border-bottom: 1px solid #f3f4f6;
    align-items: center;
  }

  tbody td {
    border: none;
    padding: 0;
  }

  .checkbox-cell {
    grid-area: check;
    width: auto;
  }

  .thumb-cell {
    grid-area: thumb;
    width: auto;
  }

  .filename {
    grid-area: name;
    max-width: none;
    min-width: 0;
    font-weight: 500;
    align-self: end;
  }

  .size,
  .date {
    font-size: 0.8125rem;
    align-self: start;
  }

  .size {
    grid-area: size;
  }

  .date {
    grid-area: date;
  }

  .actions {
    grid-area: actions;
    margin-top: 0.5rem;
  }
}
</style>
