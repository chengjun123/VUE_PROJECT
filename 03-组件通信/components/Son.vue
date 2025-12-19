<template>
  <div class="son" style="border:3px solid #000;margin:10px">
    我是son组件{{title}}
    <button @click="changeFn">修改title</button>
    <!-- 3.直接使用props的值 -->
  </div>
</template>

<script>
export default {
  name: 'Son-Child',
  // 2.通过props来接受
  props:['title'],
  methods:{
    changeFn(){
      this.$emit('changeTitle','坚持学习')
    }
  }
  
}
</script>

<style>

</style>