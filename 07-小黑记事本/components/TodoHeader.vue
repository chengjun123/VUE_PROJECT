<script>
export default {
  data(){
    return{
      hobby:''
    }
  },
  methods:{
    addInfo(){
      if(this.hobby.trim() === ''){
        alert('任务名称不能为空')
        return
      }
      this.$emit('addInfo',this.hobby)
      this.hobby = ''
    }
  }
}

</script>

<template>
  <!-- 输入框 -->
  <header class="header">
    <h1>小黑记事本</h1>
    <input  @keyup.enter="addInfo" v-model="hobby" placeholder="请输入任务" class="new-todo" />
    <button @click="addInfo" class="add">添加任务</button>
  </header>
</template>

<style scoped>

</style>