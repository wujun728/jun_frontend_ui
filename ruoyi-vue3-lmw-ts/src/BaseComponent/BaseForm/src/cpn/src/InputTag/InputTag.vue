<script setup lang="ts">
import type { InputInstance } from 'element-plus'
import { nextTick, ref, useTemplateRef } from 'vue'
import type { FormItemTool } from '../../../types/index.ts'
interface IProps {
  item: FormItemTool<'inputTag'>
  allDisabled: boolean
}

const { item, allDisabled } = defineProps<IProps>()
const value = defineModel<string[]>('value')
const elRef = useTemplateRef('elRef')
const getRef = () => {
  return elRef.value
}
const handleTagClick = (value: string, index: number) => {
  editIndex.value = index
  editValue.value = value
  nextTick(() => {
    allInputRefs.value[value]?.focus()
  })
}
const allInputRefs = ref<Record<string, InputInstance | null>>({})
const setItemRef = (el: InputInstance | null, type: string) => {
  allInputRefs.value[type] = el
}
const editIndex = ref(-1)
const editValue = ref('')
const keyEnter = (value: string) => {
  allInputRefs.value[value]?.blur()
}
const handleBlur = (index: number) => {
  const values = [...(value.value ?? [])]
  values[index] = editValue.value
  value.value = values
  editValue.value = ''
  editIndex.value = -1
  nextTick(() => {
    elRef.value?.focus()
  })
}
defineExpose({
  getRef,
})
</script>
<template>
  <el-input-tag
    ref="elRef"
    :disabled="allDisabled"
    :placeholder="'请输入' + item.label"
    v-model="value"
    v-bind="item.config"
    v-on="item.eventFunction || {}"
  >
    <template #tag="{ value, index }" v-if="!item.slotNames?.includes('tag')">
      <div @click="handleTagClick(value, index)" v-show="index !== editIndex">
        <span>{{ value }}</span>
      </div>
      <el-input
        v-show="index === editIndex"
        :ref="(el) => setItemRef(el as InputInstance | null, value)"
        size="small"
        v-model="editValue"
        @keyup.enter="keyEnter(value)"
        @blur="handleBlur(index)"
      >
      </el-input>
    </template>

    <template v-for="slotName in item.slotNames" #[slotName]="slotData">
      <slot :name="slotName" :slotData="slotData"> </slot>
    </template>
  </el-input-tag>
</template>

<style scoped lang="scss"></style>
