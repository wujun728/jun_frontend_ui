<script setup lang="ts">
import { useTemplateRef } from 'vue'
import { getOptions } from '../../../utils/index.js'
import type { FormItemTool } from '../../../types/index.ts'

interface IProps {
  item: FormItemTool<'selectV2'>
  allDisabled: boolean
}

const { item, allDisabled } = defineProps<IProps>()
const value = defineModel('value')
const elRef = useTemplateRef('elRef')
const getRef = () => {
  return elRef.value
}
const placeholder = computed(() => {
  if (allDisabled) {
    return ''
  }
  if (item?.config?.placeholder) {
    return item.config.placeholder
  }
  return '请选择' + item.label
})
defineExpose({
  getRef,
})
</script>
<template>
  <el-select-v2
    clearable
    ref="elRef"
    :disabled="allDisabled"
    v-model="value"
    :placeholder="placeholder"
    :options="getOptions(item)"
    v-bind="item.config"
    v-on="item.eventFunction || {}"
  >
    <template v-for="slotName in item.slotNames" #[slotName]="slotData">
      <slot :name="slotName" :slotData="slotData"> </slot>
    </template>
  </el-select-v2>
</template>

<style scoped lang="scss"></style>
