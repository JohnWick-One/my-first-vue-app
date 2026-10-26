<template>
  <div class="note-card">
    <h3>{{ title }}</h3>
    <p>count = {{ count }}（3 秒后自动变 100）</p>
    <p>这是一个单文件组件</p>
    <p>{{ message }}</p>
    <p>{{ message.toUpperCase() }}</p>
    <p>{{ 1 + 2 * 3 }}</p>
    <p>count = {{ count }}</p>

    <!-- 任务3a：事件绑定 + 方法调用 -->
    <button @click="add">+1</button>
    <button @click="sub">-1</button>

    <p v-text="rawText"></p>
    <p v-html="htmlText"></p>

    <img :src="imgSrc" :title="tipTitle" width="96" />
    <p :class="{ active: count > 0 }">count 大于 0 时这行变高亮</p>

    <button @click="count++">count +1（内联语句）</button>
    <button @click="say('你好', $event)">say（方法 + 传参）</button>

    <p>实时展示 → 姓名：{{ form.name }}｜性别：{{ form.gender }}｜爱好：{{ form.hobbies.join('、') }}</p>

    <input v-model="form.name" placeholder="输入姓名" />
    <label><input type="radio" value="男" v-model="form.gender" /> 男</label>
    <label><input type="radio" value="女" v-model="form.gender" /> 女</label>
    <label><input type="checkbox" value="篮球" v-model="form.hobbies" /> 篮球</label>
    <label><input type="checkbox" value="编程" v-model="form.hobbies" /> 编程</label>

    <button @click="show = !show">切换显隐（观察 DevTools 元素面板）</button>
    <p v-if="show">v-if：条件为真我才被"渲染"出来</p>
    <p v-else>v-else：上面条件为假时才轮到我</p>
    <p v-show="show">v-show：我一直存在，只是被 display:none 藏起来</p>

    <ul>
      <li v-for="(subject, index) in subjects" :key="index">
        {{ index }} - {{ subject }}
      </li>
    </ul>

  </div>
</template>

<script>
export default {
  name: 'NoteCard',
  data() {
    return {
      title: '我的第一条笔记',
      message: 'hello vue',
      count: 0,
      rawText: '<b>我是 v-text 的纯文本</b>',    // 页面原样显示这串字符
      htmlText: '<b>我是 v-html 解析出的加粗</b>',  // 页面显示被 <b> 加粗的文字
      imgSrc: 'https://vuejs.org/images/logo.svg',
      tipTitle: '我是 :title 绑定的悬停提示',
      form: { name: '', gender: '', hobbies: [] }
    }
  },
  methods: {
    say(word, event) {
      alert(word + '｜事件类型：' + event.type)
    }
  },
  mounted() {
    // 挂载完成后自动执行一次
    setTimeout(() => {
      this.count = 100
    }, 3000)
  },
  // 新增：方法集，和 data、mounted 同级
  methods: {
    add() {
      this.count++
    },
    sub() {
      this.count--
    }
  }
}
subjects: ['语文', '数学', 'Vue']
</script>

<style scoped>
.note-card {
  border: 1px solid #42b883;
  padding: 10px 16px;
  border-radius: 6px;
}
.active { color: #42b883; 
  font-weight: bold;
}
button {
  margin: 0 4px;
  padding: 4px 10px;
}
</style>
