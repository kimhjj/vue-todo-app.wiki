# Vue Directive 실습

## Tools
https://jsbin.com


## HTML
```
<!DOCTYPE html>
<html>
<body>
<script src="https://unpkg.com/vue/dist/vue.js"></script>
  <div id="app">
    <h1>directive: text, html</h1>
    <h2>Hello, {{name}}</h2>
    <h2 v-text="name"></h2>
    <h2>Hello, <span v-text="name"></span></h2>
    <h2>Hello, <span v-text="name_i"></span></h2>
    <h2>Hello, <span v-html="name_i"></span></h2>
    
    
    <h1>directive: show, if</h1>
    <h2>Hello, <span v-show="flag" v-text="name"></span></h2>
    <h2>Hello, <span v-if="value > 5" v-text="name"></span></h2>
    
    
    <h1>directive: bind</h1>
    <h2>bind: html 속성의 값을 동적으로</h2>
    <h2>:만 있으면 bind 썼다는 것</h2>
    <img v-bind:src="vuelogo">
    <img :src="vuelogo">
    <img :src="flag? vuelogo : anglogo">
    
    
    <h1>directive: for</h1>
    <ul>
      <li v-for="todo in todos">
        {{todo.text}}
      </li>
    </ul>
    <ul>
      <li v-for="(todo, index) in todos">
        {{index}} {{todo.text}}
      </li>
    </ul>
    
    
    <h1>directive: model -> input</h1>
    <h2>양방향 통신</h2>
    <h2>input에 입력한 값이 name 변수에 영향을 끼침</h2>
    <h2>Hello, {{name}}</h2>
    <input type="text" v-model="name">
    
    
    <h1>directive: model -> checkbox</h1>
    <input type="checkbox" v-model="flag">
    <img :src="flag? vuelogo : anglogo">
    
    
    <h1>directive: on</h1>
    <h2>카운터 {{number}}</h2>
    <button v-on:click="increment">증가</button>
    <button v-on:click="decrement">감소</button>
  </div>
  <div>바로바로</div>
  <div>바뀌는구나</div>
</body>
</html>
```

## Script
```
var app = new Vue({
  el: '#app',
  data: {
    name: 'VueJS.',
    name_i: '<i>VueJS.</i>',
    flag: false,
    value: 10,
    number: 0,
    vuelogo: 'https://vuejs.org/images/logo.png',
    anglogo:
'https://angular.io/assets/images/logos/angular/angular.svg',
    todos: [
      { text: 'Vue.js 튜토리얼 작성하기' },
      { text: 'Webpack2 알아보기' },
      { text: '사이드 프로젝트 진행하기' }
    ]
  },
  methods: {
    increment: function() {
      this.number++;
    },
    decrement() {
      this.number--;
    }
  }
});
```

## CSS
```
h1 {
 font-size: 30px
}
h2 {
 font-size: 14px
}
```