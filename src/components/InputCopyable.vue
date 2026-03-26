<script setup lang="ts">
import { computed } from 'vue';
import { useVModel } from '@vueuse/core';
import { useCopy } from '@/composable/copy';
import { translate as t } from '@/plugins/i18n.plugin';

const props = defineProps<{
  value: string
  multiline?: boolean
  rows?: number | string
  autosize?: boolean
  readonly?: boolean
  type?: 'text' | 'password' | 'number'
}>();
const emit = defineEmits(['update:value']);

const vModelValue = useVModel(props, 'value', emit);
const { copy, isJustCopied } = useCopy({ source: vModelValue, createToast: false });
const tooltipText = computed(() => isJustCopied.value ? t('inputCopyable.copied') : t('inputCopyable.copy'));
</script>

<template>
  <c-input-text
    v-model:value="vModelValue"
    :multiline="multiline"
    :rows="rows"
    :autosize="autosize"
    :readonly="readonly"
    :type="type"
  >
    <template #suffix>
      <n-tooltip trigger="hover">
        <template #trigger>
          <c-button circle variant="text" size="small" @click="copy()">
            <icon-mdi-content-copy />
          </c-button>
        </template>
        {{ tooltipText }}
      </n-tooltip>
    </template>
  </c-input-text>
</template>
