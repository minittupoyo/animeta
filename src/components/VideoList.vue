<script setup lang="ts">
import { computed, ref } from 'vue';
import {
  FolderPlus,
  Plus,
  Upload,
  WandSparkles,
  Eye,
  EyeOff,
} from '@lucide/vue';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import {
  Dialog,
  DialogContent,
  DialogHeader,
  DialogTitle,
  DialogDescription,
  DialogFooter,
} from '@/components/ui/dialog';
import VideoEntry from '@/components/VideoEntry.vue';
import { useAppStore } from '@/stores/app';
import { labelForEpisode, type ImportedFile } from '@/lib/types';
const store = useAppStore();
const editing = ref<ImportedFile | null>(null);
const selection = ref('');
const number = ref('');
const label = ref('');
const subtitle = ref('');
const editError = ref('');
const showEmpty = ref(true);
const details = computed(() =>
  editing.value
    ? store.preview?.rows.find((r) => r.fileId === editing.value!.id)
    : undefined,
);
const groups = computed(() => {
  const byEpisode = new Map<number, ImportedFile[]>();
  const loose: ImportedFile[] = [];
  const known = new Set(store.episodes.map((e) => e.annictId));
  for (const file of store.files) {
    const a = store.assignments[file.id];
    if (a && !a.workOnly && a.episodeId != null && known.has(a.episodeId)) {
      const list = byEpisode.get(a.episodeId) ?? [];
      list.push(file);
      byEpisode.set(a.episodeId, list);
    } else loose.push(file);
  }
  return { byEpisode, loose };
});
const episodeRows = computed(() =>
  store.episodes
    .map((episode) => ({
      episode,
      files: groups.value.byEpisode.get(episode.annictId) ?? [],
    }))
    .filter((r) => showEmpty.value || r.files.length),
);
const assignedEpisodes = computed(() => groups.value.byEpisode.size);
function assignTo(episodeId: number, event: Event) {
  const select = event.target as HTMLSelectElement;
  const a = store.assignments[select.value];
  if (a) {
    a.workOnly = false;
    a.episodeId = episodeId;
    a.manualNumber = null;
    a.manualLabel = null;
    a.manualTitle = null;
  }
  select.value = '';
}
function openEdit(file: ImportedFile) {
  const a = store.assignments[file.id]!;
  editing.value = file;
  selection.value = a.workOnly
    ? 'work'
    : a.episodeId == null
      ? ''
      : String(a.episodeId);
  number.value = a.manualNumber == null ? '' : String(a.manualNumber);
  label.value = a.manualLabel ?? '';
  subtitle.value = a.manualTitle ?? '';
  editError.value = '';
}
function saveEdit() {
  if (!editing.value) return;
  if (
    number.value &&
    (!/^\d+$/.test(number.value) || Number(number.value) > 9999)
  ) {
    editError.value = '話数は0〜9999の整数を入力してください';
    return;
  }
  const a = store.assignments[editing.value.id]!;
  a.workOnly = selection.value === 'work';
  a.episodeId =
    selection.value === 'work' || !selection.value
      ? null
      : Number(selection.value);
  a.manualNumber = number.value ? Number(number.value) : null;
  a.manualLabel = label.value.trim() || null;
  a.manualTitle = subtitle.value.trim() || null;
  editing.value = null;
}
const allSelected = computed(
  () =>
    store.files.length > 0 &&
    store.files.every((f) => store.assignments[f.id]?.enabled),
);
function selectAll(event: Event) {
  const enabled = (event.target as HTMLInputElement).checked;
  for (const f of store.files) store.assignments[f.id]!.enabled = enabled;
}
</script>

<template>
  <section
    class="panel flex min-h-0 flex-col overflow-hidden min-[1100px]:flex-1"
  >
    <div
      class="flex flex-wrap items-center justify-between gap-3 border-b px-5 py-3"
    >
      <div class="flex items-center gap-3">
        <input
          type="checkbox"
          :checked="allSelected"
          :disabled="store.locked || !store.files.length"
          aria-label="すべての動画を選択"
          class="size-4 accent-primary"
          @change="selectAll"
        />
        <h2 class="font-semibold">エピソードと動画</h2>
        <span class="text-xs text-muted-foreground"
          >{{ store.files.length }}本 · {{ store.selectedCount }}本選択<template
            v-if="store.episodes.length"
          >
            · {{ assignedEpisodes }}/{{
              store.episodes.length
            }}話に割り当て</template
          ></span
        >
      </div>
      <div class="flex flex-wrap gap-2">
        <Button
          variant="outline"
          size="sm"
          :disabled="
            store.locked ||
            !store.work ||
            !store.files.length ||
            !store.episodes.length
          "
          @click="store.autoMatch()"
          ><WandSparkles aria-hidden="true" />自動マッチ</Button
        >
        <Button
          v-if="store.episodes.length"
          variant="ghost"
          size="sm"
          :aria-pressed="!showEmpty"
          @click="showEmpty = !showEmpty"
          ><EyeOff v-if="showEmpty" aria-hidden="true" /><Eye
            v-else
            aria-hidden="true"
          />{{ showEmpty ? '割り当て済みのみ表示' : '全話数を表示' }}</Button
        >
        <Button
          variant="ghost"
          size="sm"
          :disabled="store.locked || !store.files.length"
          @click="store.clearFiles()"
          >一覧をクリア</Button
        ><Button
          variant="outline"
          size="sm"
          :disabled="store.locked"
          @click="store.addFolder()"
          ><FolderPlus aria-hidden="true" />フォルダ</Button
        ><Button
          size="sm"
          variant="outline"
          :disabled="store.locked"
          @click="store.addFiles()"
          ><Plus aria-hidden="true" />動画を追加</Button
        >
      </div>
    </div>
    <div
      v-if="!store.files.length"
      class="flex min-h-56 flex-col items-center justify-center px-6 py-10 text-center"
    >
      <div
        class="mb-4 flex size-14 items-center justify-center rounded-2xl border border-dashed bg-muted/40 text-muted-foreground"
      >
        <Upload class="size-6" aria-hidden="true" />
      </div>
      <h3 class="text-base font-medium">ここに動画をドロップ</h3>
      <p class="mt-2 text-sm text-muted-foreground">MP4・MKV / フォルダ</p>
      <Button
        class="mt-5"
        variant="outline"
        :disabled="store.locked"
        @click="store.addFiles()"
        ><Plus aria-hidden="true" />動画を選択</Button
      >
    </div>
    <div
      v-else
      class="scroll-area relative max-h-[60vh] min-h-0 overflow-auto min-[1100px]:max-h-none min-[1100px]:flex-1"
    >
      <ul aria-label="エピソード別の動画" class="m-0 list-none p-0">
        <li
          v-for="r in episodeRows"
          :key="r.episode.annictId"
          class="grid grid-cols-[148px_minmax(0,1fr)] gap-x-4 border-b px-5"
        >
          <div class="min-w-0 py-3">
            <p
              class="text-[13px] font-medium"
              :class="r.files.length ? '' : 'text-muted-foreground'"
            >
              {{ labelForEpisode(r.episode) }}
            </p>
            <p
              class="truncate text-xs text-muted-foreground"
              :title="r.episode.title ?? ''"
            >
              {{ r.episode.title }}
            </p>
          </div>
          <div class="@container min-w-0 divide-y">
            <VideoEntry
              v-for="file in r.files"
              :key="file.id"
              :file="file"
              @edit="openEdit"
            />
            <div v-if="!r.files.length" class="flex items-center py-1.5">
              <label class="sr-only" :for="`assign-${r.episode.annictId}`"
                >{{ labelForEpisode(r.episode) }}に割り当てる動画</label
              >
              <select
                :id="`assign-${r.episode.annictId}`"
                class="native-select max-w-64 text-muted-foreground"
                :disabled="store.locked || !groups.loose.length"
                @change="assignTo(r.episode.annictId, $event)"
              >
                <option value="">
                  {{
                    groups.loose.length
                      ? '＋ 動画を割り当て'
                      : '割り当てる動画がありません'
                  }}
                </option>
                <option
                  v-for="file in groups.loose"
                  :key="file.id"
                  :value="file.id"
                >
                  {{ file.name }}
                </option>
              </select>
            </div>
          </div>
        </li>
      </ul>
      <section
        v-if="groups.loose.length"
        aria-label="エピソードに割り当てていない動画"
        class="m-4 rounded-lg border border-dashed bg-muted/30 px-4 py-2"
      >
        <h3 class="pt-1 text-xs font-semibold">
          エピソード未割り当て・作品単位の動画
          <span class="font-normal text-muted-foreground">{{
            groups.loose.length
          }}</span>
        </h3>
        <div class="@container divide-y">
          <VideoEntry
            v-for="file in groups.loose"
            :key="file.id"
            :file="file"
            @edit="openEdit"
          />
        </div>
      </section>
    </div>
  </section>
  <Dialog
    :open="!!editing"
    @update:open="
      (value) => {
        if (!value) editing = null;
      }
    "
    ><DialogContent class="sm:max-w-lg"
      ><DialogHeader
        ><DialogTitle>エピソードとタグの確認</DialogTitle
        ><DialogDescription class="break-all">{{
          editing?.name
        }}</DialogDescription></DialogHeader
      >
      <div>
        <label for="edit-episode" class="field-label">対応付け</label
        ><select id="edit-episode" v-model="selection" class="native-select">
          <option value="">未割り当て</option>
          <option value="work">作品単位（映画・特番）</option>
          <option
            v-for="episode in store.episodes"
            :key="episode.annictId"
            :value="String(episode.annictId)"
          >
            {{ labelForEpisode(episode) }} {{ episode.title }}
          </option>
        </select>
      </div>
      <p class="text-xs text-muted-foreground">
        任意の上書き（空欄はAnnictの値）
      </p>
      <div class="grid grid-cols-2 gap-4">
        <div>
          <label for="edit-number" class="field-label">数値の話数</label
          ><Input
            id="edit-number"
            v-model="number"
            inputmode="numeric"
            placeholder="例: 1"
          />
        </div>
        <div>
          <label for="edit-label" class="field-label">表示用の話数</label
          ><Input id="edit-label" v-model="label" placeholder="例: 番外編" />
        </div>
      </div>
      <div>
        <label for="edit-subtitle" class="field-label">サブタイトル</label
        ><Input
          id="edit-subtitle"
          v-model="subtitle"
          placeholder="Annictの値を使用"
        />
      </div>
      <div
        v-if="details"
        class="max-h-40 overflow-auto rounded-lg bg-muted p-3 text-xs"
      >
        <p class="font-medium mb-2">プレビュー済みのタグ</p>
        <dl
          v-for="(value, key) in details.tags"
          :key="key"
          class="grid grid-cols-[85px_1fr] gap-2 py-1"
        >
          <dt class="text-muted-foreground">{{ key }}</dt>
          <dd class="break-all whitespace-pre-line">
            {{ value || '（省略）' }}
          </dd>
        </dl>
        <p
          v-for="message in details.errors"
          :key="message"
          class="mt-2 text-destructive"
        >
          {{ message }}
        </p>
      </div>
      <p v-if="editError" role="alert" class="text-sm text-destructive">
        {{ editError }}
      </p>
      <DialogFooter
        ><Button variant="outline" @click="editing = null">キャンセル</Button
        ><Button @click="saveEdit">適用</Button></DialogFooter
      >
    </DialogContent></Dialog
  >
</template>
