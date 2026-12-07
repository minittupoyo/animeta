<script setup lang="ts">
import { computed } from 'vue';
import {
  CircleAlert,
  CircleCheck,
  FileVideo,
  LoaderCircle,
  Pencil,
  Trash2,
} from '@lucide/vue';
import { Button } from '@/components/ui/button';
import { Badge } from '@/components/ui/badge';
import { useAppStore } from '@/stores/app';
import { labelForEpisode, statusLabels, type ImportedFile } from '@/lib/types';
const props = defineProps<{ file: ImportedFile }>();
defineEmits<{ edit: [file: ImportedFile] }>();
const store = useAppStore();
const assignment = computed(() => store.assignments[props.file.id]!);
const row = computed(() =>
  store.preview?.rows.find((r) => r.fileId === props.file.id),
);
const result = computed(() =>
  store.job?.items.find((i) => i.row.fileId === props.file.id),
);
const selection = computed(() =>
  assignment.value.workOnly
    ? 'work'
    : assignment.value.episodeId == null
      ? ''
      : String(assignment.value.episodeId),
);
const summary = computed(() => {
  if (result.value)
    return statusLabels[result.value.status] || result.value.status;
  if (row.value?.errors.length) return '要確認';
  if (!assignment.value.enabled) return '除外';
  if (row.value) return '準備完了';
  return assignment.value.workOnly || assignment.value.episodeId
    ? '対応済み'
    : '未割り当て';
});
const tone = computed(() => {
  if (['要確認', '失敗', '未割り当て'].includes(summary.value)) return 'bad';
  if (['対応済み', '準備完了', '完了'].includes(summary.value)) return 'good';
  return 'neutral';
});
const edited = computed(
  () =>
    !!assignment.value.manualTitle ||
    !!assignment.value.manualLabel ||
    assignment.value.manualNumber !== null,
);
function setEpisode(event: Event) {
  const value = (event.target as HTMLSelectElement).value;
  const a = assignment.value;
  a.workOnly = value === 'work';
  a.episodeId = value === 'work' || !value ? null : Number(value);
  a.manualNumber = null;
  a.manualLabel = null;
  a.manualTitle = null;
}
</script>
<template>
  <div
    class="grid grid-cols-[20px_minmax(0,1fr)_auto] items-center gap-x-3 gap-y-1 py-2.5 @[620px]:grid-cols-[20px_minmax(0,1fr)_190px_auto]"
    :class="{ 'opacity-60': !assignment.enabled }"
  >
    <input
      v-model="assignment.enabled"
      type="checkbox"
      :disabled="store.locked"
      :aria-label="`${file.name}を処理対象にする`"
      class="size-4 accent-primary"
    />
    <div class="min-w-0">
      <div class="flex items-center gap-2">
        <FileVideo
          class="size-4 shrink-0 text-muted-foreground"
          aria-hidden="true"
        />
        <span class="truncate text-[13px] font-medium" :title="file.path">{{
          file.name
        }}</span>
      </div>
      <p
        v-if="row"
        class="mt-1 truncate text-xs text-primary"
        :title="row.outputPath"
      >
        → {{ row.outputName }}
      </p>
      <p
        v-if="row?.errors.length"
        class="mt-1 truncate text-xs text-destructive"
        :title="row.errors.join('\n')"
      >
        {{ row.errors[0] }}
      </p>
      <p
        v-else-if="result?.error"
        class="mt-1 truncate text-xs text-destructive"
        :title="result.error"
      >
        {{ result.error }}
      </p>
    </div>
    <div class="col-start-2 @[620px]:col-start-auto">
      <select
        :value="selection"
        :disabled="store.locked || !store.work"
        :aria-label="`${file.name}のエピソード`"
        class="native-select"
        @change="setEpisode"
      >
        <option value="">エピソードを選択</option>
        <option value="work">作品単位（映画・特番）</option>
        <option
          v-for="episode in store.episodes"
          :key="episode.annictId"
          :value="episode.annictId"
        >
          {{ labelForEpisode(episode) }} {{ episode.title }}
        </option>
      </select>
      <p v-if="edited" class="mt-1 text-xs text-muted-foreground">
        手動編集あり
      </p>
    </div>
    <div
      class="col-start-3 row-start-1 flex items-center justify-end gap-1 @[620px]:col-start-auto @[620px]:row-start-auto"
    >
      <Badge
        variant="secondary"
        class="gap-1.5 text-[11px]"
        :class="
          tone === 'bad'
            ? 'bg-destructive/10 text-destructive'
            : tone === 'good'
              ? 'bg-emerald-500/10 text-emerald-700 dark:text-emerald-300'
              : ''
        "
        ><CircleCheck
          v-if="tone === 'good'"
          class="size-3"
          aria-hidden="true"
        />
        <CircleAlert
          v-else-if="tone === 'bad'"
          class="size-3"
          aria-hidden="true"
        />
        <LoaderCircle
          v-else-if="summary === '処理中'"
          class="size-3 animate-spin"
          aria-hidden="true"
        />{{ summary }}</Badge
      >
      <Button
        variant="ghost"
        size="icon-sm"
        :disabled="store.locked"
        :aria-label="`${file.name}の詳細を編集`"
        @click="$emit('edit', file)"
        ><Pencil class="size-3.5"
      /></Button>
      <Button
        variant="ghost"
        size="icon-sm"
        :disabled="store.locked"
        :aria-label="`${file.name}を一覧から削除`"
        @click="store.removeFile(file.id)"
        ><Trash2 class="size-3.5"
      /></Button>
    </div>
  </div>
</template>
