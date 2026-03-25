<template>
  <li>
    {{ text }}
    <button @click="$emit('delete')">X</button>
  </li>
</template>

<script>
export default {
  props: ["text"]
}
</script>