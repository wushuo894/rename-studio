<script setup>
import {Monitor, Moon, Sun} from '@lucide/vue'
import {computed, ref, watchEffect} from 'vue'
import {useTheme} from 'vuetify'

const storageKey = 'rename-studio.theme'
const options = [
  {value: 'system', label: '跟随系统', icon: Monitor},
  {value: 'light', label: '浅色', icon: Sun},
  {value: 'dark', label: '深色', icon: Moon},
]

/** 首次启动或本地存储不可用时，使用系统外观。 */
function loadPreference() {
  try {
    const saved = localStorage.getItem(storageKey)
    return options.some(option => option.value === saved) ? saved : 'system'
  } catch {
    return 'system'
  }
}

const theme = useTheme()
const preference = ref(loadPreference())
const currentOption = computed(() => options.find(option => option.value === preference.value))
theme.change(preference.value)

// 同步实际生效的外观，让自定义控件和挂到页面根节点的弹窗使用同一套配色。
watchEffect(() => {
  document.documentElement.dataset.theme = theme.name.value
})

/** 每次点击切换到下一种外观，最后回到跟随系统。 */
function cycleTheme() {
  const currentIndex = options.indexOf(currentOption.value)
  const {value} = options[(currentIndex + 1) % options.length]
  preference.value = value
  theme.change(value)
  try {
    localStorage.setItem(storageKey, value)
  } catch {
    // 存储受限时仍保留当前窗口的选择。
  }
}
</script>

<template>
  <v-btn icon variant="text" size="small" :aria-label="`切换主题，当前为${currentOption.label}`"
         :title="`主题 · ${currentOption.label}`" @click="cycleTheme">
    <component :is="currentOption.icon" :size="17" aria-hidden="true"/>
  </v-btn>
</template>
