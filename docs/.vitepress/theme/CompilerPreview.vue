<script setup>
import { ref } from 'vue'

const stages = [
  {
    name: 'Lex',
    summary: 'Split the source into tokens.',
    text: 'IF · Identifier(score) · >= · Number(80) · THEN'
  },
  {
    name: 'Parse',
    summary: 'Group the tokens into a structured statement.',
    text: 'IfStatement → Condition, ThenBranch'
  },
  {
    name: 'Evaluate',
    summary: 'Evaluate the condition and run the matching branch.',
    text: 'score = 92  →  condition is true  →  Pass'
  }
]
const activeStage = ref(0)
</script>

<template>
  <aside class="compiler" aria-labelledby="compiler-title">
    <div class="compiler-titlebar">
      <span class="compiler-dots" aria-hidden="true"><i></i><i></i><i></i></span>
      <h2 id="compiler-title">Compiler walkthrough</h2>
      <span class="compiler-file">example.pas</span>
    </div>
    <pre class="compiler-code" aria-label="Illustrative Pascal-like source code"><code><span class="code-line"><span aria-hidden="true" class="line-number">1</span><span class="keyword">if</span> score <span class="operator">&gt;=</span> <span class="number">80</span> <span class="keyword">then</span></span>
<span class="code-line"><span aria-hidden="true" class="line-number">2</span>  <span class="call">writeln</span>(<span class="string">'Pass'</span>)</span>
<span class="code-line"><span aria-hidden="true" class="line-number">3</span><span class="keyword">else</span></span>
<span class="code-line"><span aria-hidden="true" class="line-number">4</span>  <span class="call">writeln</span>(<span class="string">'Try again'</span>);</span></code></pre>
    <div class="compiler-stages" role="group" aria-label="Compiler stages">
      <button
        v-for="(stage, index) in stages"
        :key="stage.name"
        type="button"
        :aria-pressed="index === activeStage"
        aria-controls="compiler-result"
        @click="activeStage = index"
      >{{ stage.name }}</button>
    </div>
    <div id="compiler-result" class="compiler-result" aria-live="polite">
      <code>{{ stages[activeStage].text }}</code>
      <p>{{ stages[activeStage].summary }}</p>
    </div>
  </aside>
</template>
