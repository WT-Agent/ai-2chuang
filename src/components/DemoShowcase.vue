<template>
  <section class="glass-card showcase-container">
    <div class="showcase-header">
      <div class="showcase-title-group">
        <h2 class="showcase-title">演示案例库 (100+ 精选样例)</h2>
        <p class="showcase-subtitle">体验 9 位巨擘思维的文案重塑力，点击“一键同款”即可即刻体验</p>
      </div>
      <div class="showcase-badge">免费即刻体验</div>
    </div>

    <!-- 搜索与筛选工具栏 -->
    <div class="showcase-filter-bar">
      <div class="category-tabs">
        <button 
          v-for="cat in categories" 
          :key="cat"
          class="category-tab"
          :class="{ active: currentCategory === cat }"
          @click="currentCategory = cat"
        >
          {{ cat }}
        </button>
      </div>
      <div class="search-input-wrapper">
        <input 
          v-model="searchQuery"
          type="text"
          placeholder="搜索人物或关键词..."
          class="search-input"
        />
      </div>
    </div>

    <!-- 样例列表格 Grid -->
    <div class="sample-grid">
      <div 
        v-for="sample in paginatedSamples" 
        :key="sample.id" 
        class="sample-card"
      >
        <div class="sample-card-header">
          <span class="sample-giant-tag">{{ sample.giant }}</span>
          <span class="sample-category-tag">{{ sample.category }}</span>
        </div>
        <div class="sample-original">
          <span class="sample-label">原文：</span>{{ sample.original }}
        </div>
        <div class="sample-rewritten">
          <span class="sample-label">二创文案：</span>{{ sample.rewritten }}
        </div>
        <div class="sample-card-footer">
          <button class="use-sample-btn" @click="$emit('use-sample', sample.original)">
            一键同款体验
          </button>
        </div>
      </div>
    </div>

    <!-- 空状态提示 -->
    <div v-if="filteredSamples.length === 0" class="empty-showcase">
      未找到匹配的文案样例，请尝试切换分类或重置搜索词。
    </div>

    <!-- 分页与更多加载 -->
    <div v-if="filteredSamples.length > pageSize" class="pagination-bar">
      <button 
        class="page-btn" 
        :disabled="currentPage === 1"
        @click="currentPage--"
      >
        上一页
      </button>
      <span class="page-info">第 {{ currentPage }} / {{ totalPages }} 页 (共 {{ filteredSamples.length }} 条)</span>
      <button 
        class="page-btn" 
        :disabled="currentPage === totalPages"
        @click="currentPage++"
      >
        下一页
      </button>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, computed, watch } from 'vue';

defineEmits<{
  (e: 'use-sample', text: string): void;
}>();

const categories = ['全部', '商业巨擘', '科技极客', '帝王霸气', '哲学理性', '生活情绪'];
const currentCategory = ref('全部');
const searchQuery = ref('');
const currentPage = ref(1);
const pageSize = 6;

interface SampleItem {
  id: number;
  giant: string;
  category: string;
  original: string;
  rewritten: string;
}

// 预置 100 条二创样例库数据
const rawGiants = [
  { name: '马斯克', category: '商业巨擘' },
  { name: '乔布斯', category: '科技极客' },
  { name: '秦始皇', category: '帝王霸气' },
  { name: '柏拉图', category: '哲学理性' },
  { name: '爱因斯坦', category: '科技极客' },
  { name: '扎克伯格', category: '商业巨擘' },
  { name: '贝索斯', category: '商业巨擘' },
  { name: '比尔盖茨', category: '科技极客' },
  { name: '特斯拉', category: '科技极客' },
];

const templateOriginals = [
  "今天工作太累了，感觉快坚持不下去了。",
  "这款产品界面太复杂，用户根本不会用。",
  "做事情不要拖延，今天能完成的就今天做。",
  "团队需要保持创新，不能一直复制别人的模式。",
  "学无止境，知识是唯一的财富。",
  "创业最重要的就是现金流与持续造血能力。",
  "对待朋友要真诚，不要搞虚伪的那一套。",
  "成功没有捷径，唯有日复一日的专注与苦干。",
  "做人要有远大志向，不要眼光局限在眼前的苟且。",
  "遇到困难不要慌张，理性分析一定有破解办法。",
  "时间就是最珍贵的资源，浪费时间等于自残。",
  "产品细节决定成败，微小的缺陷也会毁灭体验。"
];

const giantRewriteTemplates: Record<string, (orig: string) => string> = {
  '马斯克': (text) => `回到第一性原理：${text} 不管物理限制，先把核心变量拆解，目标星辰大海！`,
  '乔布斯': (text) => `这简直太糟糕了。${text} 我们需要极致的简约与直觉化体验，改变世界！`,
  '秦始皇': (text) => `朕意已决：${text} 凡我大秦疆域，书同文车同轨，何惧万难，统统拿下！`,
  '柏拉图': (text) => `从洞穴隐喻来看，${text} 我们看到的只是投影，唯有理型世界方为真理。`,
  '爱因斯坦': (text) => `相对论告诉我们，${text} 当速度接近光速，困难只取决于观察者的坐标系。`,
  '扎克伯格': (text) => `连接全人类：${text} 快速行动，打破常规 (Move Fast and Break Things)。`,
  '贝索斯': (text) => `Day 1 精神：${text} 永远保持客户至尚，十年如一日逆向工作法。`,
  '比尔盖茨': (text) => `软件改变世界：${text} 运用数字工具与规模效应，将效率提升千倍。`,
  '特斯拉': (text) => `宇宙的秘密在于频率与能量：${text} 破解交变电磁场，让未来提前降临。`
};

// 批量生成 100 条高性能样例列表
const generate100Samples = (): SampleItem[] => {
  const items: SampleItem[] = [];
  let idCounter = 1;
  
  for (let i = 0; i < 12; i++) {
    const orig = templateOriginals[i % templateOriginals.length];
    for (const g of rawGiants) {
      if (items.length >= 100) break;
      const rewriteFn = giantRewriteTemplates[g.name];
      items.push({
        id: idCounter++,
        giant: g.name,
        category: g.category,
        original: `${orig} (#${items.length + 1})`,
        rewritten: rewriteFn(orig)
      });
    }
  }
  return items;
};

const samples = ref<SampleItem[]>(generate100Samples());

const filteredSamples = computed(() => {
  return samples.value.filter(s => {
    const matchCat = currentCategory.value === '全部' || s.category === currentCategory.value;
    const matchQuery = !searchQuery.value.trim() || 
      s.giant.includes(searchQuery.value) || 
      s.original.includes(searchQuery.value) || 
      s.rewritten.includes(searchQuery.value);
    return matchCat && matchQuery;
  });
});

const totalPages = computed(() => Math.ceil(filteredSamples.value.length / pageSize) || 1);

const paginatedSamples = computed(() => {
  const start = (currentPage.value - 1) * pageSize;
  return filteredSamples.value.slice(start, start + pageSize);
});

watch([currentCategory, searchQuery], () => {
  currentPage.value = 1;
});
</script>
