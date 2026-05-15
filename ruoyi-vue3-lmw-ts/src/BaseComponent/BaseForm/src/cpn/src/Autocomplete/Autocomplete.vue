<script setup lang="ts">
import { useTemplateRef } from 'vue'
import type { FormItemTool } from '../../../types/index.ts'

interface IProps {
  item: FormItemTool<'autocomplete'>
  allDisabled: boolean
}
const { item, allDisabled } = defineProps<IProps>()
const emits = defineEmits<{
  keyUpEnter: [event: KeyboardEvent, item: FormItemTool<'autocomplete'>]
}>()
const value = defineModel<string>('value')
const keyUpEnter = (
  event: KeyboardEvent,
  currentItem: FormItemTool<'autocomplete'>
) => {
  emits('keyUpEnter', event, currentItem)
}
const elRef = useTemplateRef('elRef')
const getRef = () => {
  return elRef.value
}
defineExpose({
  getRef,
})
</script>
<template>
  <el-autocomplete
    ref="elRef"
    clearable
    :disabled="allDisabled"
    :placeholder="'请输入' + item.label"
    v-model="value"
    @keyup.enter="keyUpEnter($event, item)"
    v-bind="item.config"
    v-on="item.eventFunction || {}"
  >
    <template v-for="slotName in item.slotNames" #[slotName]="slotData">
      <slot :name="slotName" :slotData="slotData"> </slot>
    </template>
  </el-autocomplete>
</template>

<style scoped lang="scss"></style>
