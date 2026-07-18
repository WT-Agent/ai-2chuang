<template>
  <div class="app-container">
    <header>
      <h1>{{ appTitle }}</h1>
      <p>智能 AI 体验引擎 · 开启创作灵感</p>
    </header>

    <!-- 活跃动态 -->
    <UserTicker />

    <!-- 核心卡片 -->
    <main class="glass-card input-group">
      <div class="selector-group">
        <label class="selector-label">输入您要生成的内容或要求</label>
        <textarea 
          v-model="userInput" 
          placeholder="比如：帮我写一段表达工作辛苦但充满希望的总结..."
        ></textarea>
      </div>

      <div class="selector-group">
        <label class="selector-label">选择生成风格</label>
        <div class="style-selector">
          <button 
            v-for="style in styleOptions" 
            :key="style.value"
            class="style-option"
            :class="{ active: activeStyle === style.value }"
            @click="activeStyle = style.value"
          >
            {{ style.label }}
          </button>
        </div>
      </div>

      <button 
        class="action-btn" 
        :disabled="loading || !userInput.trim()"
        @click="handleGenerate"
      >
        {{ loading ? '正在飞速生成中...' : '开始一键生成' }}
      </button>

      <!-- 异常提示 -->
      <div v-if="errorMsg" style="color: var(--accent-color); font-size: 0.85rem; text-align: center; margin-top: 0.5rem;">
        {{ errorMsg }}
      </div>
    </main>

    <!-- 生成结果卡片 / 历史记录视图 -->
    <section class="glass-card">
      <div class="card-tabs">
        <button class="tab-btn" :class="{ active: !showHistory }" @click="showHistory = false">
          二创生成
        </button>
        <button class="tab-btn" :class="{ active: showHistory }" @click="showHistory = true">
          历史记录 ({{ historyList.length }})
        </button>
      </div>

      <div v-if="showHistory" class="history-view">
        <div class="history-header">
          <span>本地生成记录列表</span>
          <button v-if="historyList.length > 0" class="clear-all-btn" @click="clearAllHistory">清空全部</button>
        </div>

        <div v-if="historyList.length === 0" class="empty-state">
          <p>暂无历史生成记录</p>
        </div>

        <div v-else class="history-grid">
          <div v-for="item in historyList" :key="item.id" class="history-card">
            <div class="h-card-header">
              <span class="h-card-style">{{ item.styleLabel }}</span>
              <span class="h-card-time">{{ item.timestamp }}</span>
            </div>
            
            <div class="h-card-body">
              <p class="h-card-input"><strong>原文：</strong>{{ item.input }}</p>
              <div v-if="item.isImage" class="h-card-preview-img-wrapper">
                <img :src="item.output" alt="Preview" class="h-card-preview-img" />
              </div>
              <p v-else class="h-card-excerpt"><strong>生成：</strong>{{ item.output }}</p>
            </div>

            <div class="h-card-actions">
              <button class="h-action-btn load-btn" @click="selectHistoryItem(item)">
                加载详情
              </button>
              <button class="h-action-btn delete-btn" @click="deleteHistoryRecord(item.id)">
                删除
              </button>
            </div>
          </div>
        </div>
      </div>

      <div v-else>
        <!-- 加载中骨架屏 -->
        <div v-if="loading" class="skeleton">
          <div class="skeleton-line" style="width: 80%"></div>
          <div class="skeleton-line" style="width: 95%"></div>
          <div class="skeleton-line" style="width: 60%"></div>
        </div>

        <!-- 渲染结果 -->
        <div v-else-if="result">
          <div class="result-header">
            <span class="result-title">生成结果</span>
            <div class="button-actions">
              <button v-if="result && !isImageProject" class="icon-btn" @click="copyText">
                {{ copied ? '已复制' : '复制文案' }}
              </button>
              <button v-if="result" class="icon-btn" @click="showShareGuide = true">
                分享朋友圈
              </button>
              <a v-if="result && isImageProject" :href="result" target="_blank" download class="icon-btn" style="text-decoration: none;">
                查看原图
              </a>
            </div>
          </div>
          <img v-if="isImageProject" :src="result" alt="Generated visual" class="image-output" />
          <div v-else class="output-content">{{ result }}</div>
        </div>

        <div v-else class="empty-result-state">
          <p style="color: var(--text-secondary); text-align: center; padding: 2rem 0; font-size: 0.9rem; margin: 0;">
            请在上方输入文案并选择风格，然后点击一键生成获取结果。
          </p>
        </div>
      </div>
    </section>

    <!-- 底部隐私与服务条款链接 -->
    <footer class="footer-links">
      <button class="footer-link-btn" @click="showPrivacy = true">Privacy Policy</button>
      <button class="footer-link-btn" @click="showTerms = true">Terms of Service</button>
      <button class="footer-link-btn" @click="showContact = true">Contact Us</button>
    </footer>

    <!-- 隐私政策弹窗 -->
    <div v-if="showPrivacy" class="modal-overlay" @click.self="showPrivacy = false">
      <div class="modal-content">
        <h3>Privacy Policy</h3>
        <div class="modal-text-content modal-scroll-area">
          <p>我们非常重视您的隐私。您在本应用中输入的所有文本或图像提示词仅用于实时大模型生成，我们不会在服务器端进行永久存储或记录。</p>
          <p>为了记录您的免费额度，本应用会在您的浏览器本地（localStorage）记录试用次数与解锁状态。</p>
        </div>
        <button class="modal-btn" @click="showPrivacy = false">关闭</button>
      </div>
    </div>

    <!-- 服务条款弹窗 -->
    <div v-if="showTerms" class="modal-overlay" @click.self="showTerms = false">
      <div class="modal-content">
        <h3>Terms of Service</h3>
        <div class="modal-text-content modal-scroll-area">
          <p>欢迎使用我们的 AI 微应用服务。使用本应用即代表您同意并承诺遵守当地有关人工智能生成内容（AIGC）的法律法规。</p>
          <p>所有生成结果均由 AI 模型计算产生，本应用不对生成内容的准确性、完整性及合法性承担任何直接或间接法律责任。</p>
        </div>
        <button class="modal-btn" @click="showTerms = false">关闭</button>
      </div>
    </div>

    <!-- 联系我们弹窗 -->
    <div v-if="showContact" class="modal-overlay" @click.self="showContact = false">
      <div class="modal-content">
        <h3>Contact Us</h3>
        <div class="modal-text-content">
          <p>如果您在使用过程中遇到任何问题，或有合作意向，可以通过以下方式联系我们：</p>
          <p>微信公众号/联系文案: <span style="color: var(--primary-color); font-weight: bold;">{{ wechatId }}</span></p>
          <p>支持反馈邮箱: <span style="color: var(--primary-color);">support@example.com</span></p>
        </div>
        <button class="modal-btn" @click="showContact = false">关闭</button>
      </div>
    </div>

    <!-- 裂变拦截弹窗 -->
    <FissionModal 
      :visible="showFission" 
      :wechat-id="wechatId"
      @unlocked="handleUnlocked"
    />
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';
import UserTicker from './components/UserTicker.vue';
import FissionModal from './components/FissionModal.vue';
import appConfig from './config.json';

// 读取动态配置文件配置
const appTitle = ref(appConfig.title || 'AI微应用');
const wechatId = ref(appConfig.wechatId || 'ai_wuxian_xyz');
const promptTopic = ref(appConfig.promptTopic || '');

const userInput = ref('');
const loading = ref(false);
const errorMsg = ref('');
const result = ref('');
const copied = ref(false);
const showFission = ref(false);
const showPrivacy = ref(false);
const showTerms = ref(false);
const showContact = ref(false);
const showShareGuide = ref(false);

interface HistoryItem {
  id: string;
  timestamp: string;
  input: string;
  output: string;
  styleLabel: string;
  isImage: boolean;
}

const historyList = ref<HistoryItem[]>([]);
const showHistory = ref(false);

// 判断当前项目是文本类还是图像/多模态类
const isImageProject = computed(() => {
  return appConfig.type === 'image';
});

// 根据生成类别提供不同的风格预设
const styleOptions = computed(() => {
  if (isImageProject.value) {
    return [
      { label: '写真照片', value: '<photography>' },
      { label: '卡通动漫', value: '<anime>' },
      { label: '水彩画卷', value: '<watercolor>' },
      { label: '插画艺术', value: '<illustration>' },
    ];
  } else {
    return [
      { label: '高情商说辞', value: '高情商，委婉，有情调' },
      { label: '互联网黑话', value: '互联网大厂风格，专业，赋能' },
      { label: '情绪发疯', value: '幽默狂野，戏剧化，发疯文学' },
      { label: '赛博毒舌', value: '犀利，冰冷，带有高级嘲讽' },
    ];
  }
});

const activeStyle = ref(styleOptions.value[0].value);

const loadHistory = () => {
  try {
    const raw = localStorage.getItem('2chuang_history_records');
    historyList.value = raw ? JSON.parse(raw) : [];
  } catch (e) {
    historyList.value = [];
  }
};

const saveHistory = () => {
  localStorage.setItem('2chuang_history_records', JSON.stringify(historyList.value));
};

const addHistoryRecord = (input: string, output: string, styleVal: string) => {
  const matched = styleOptions.value.find(o => o.value === styleVal);
  const styleLabel = matched ? matched.label : '二创风格';
  
  const newItem: HistoryItem = {
    id: Date.now().toString(),
    timestamp: new Date().toLocaleString(),
    input,
    output,
    styleLabel,
    isImage: isImageProject.value
  };
  historyList.value.unshift(newItem);
  saveHistory();
};

const deleteHistoryRecord = (id: string) => {
  historyList.value = historyList.value.filter(item => item.id !== id);
  saveHistory();
};

const clearAllHistory = () => {
  if (confirm('确认清空所有历史生成记录吗？此操作不可恢复。')) {
    historyList.value = [];
    saveHistory();
  }
};

const selectHistoryItem = (item: HistoryItem) => {
  userInput.value = item.input;
  result.value = item.output;
  showHistory.value = false;
};

onMounted(() => {
  loadHistory();
});

// 判断是否达到免费次数上限
const isLimitReached = computed(() => {
  const uses = parseInt(localStorage.getItem('free_uses') || '0', 10);
  const shared = localStorage.getItem('shared_fission') === 'true';
  return uses >= 3 && !shared;
});

// 获取 API 请求端点
const apiEndpoint = import.meta.env.DEV
  ? '/api/local/generate'
  : (import.meta.env.VITE_API_ENDPOINT || 'https://api.wuxian.xyz/api/v1/generate');

const handleGenerate = async () => {
  if (isLimitReached.value) {
    showFission.value = true;
    return;
  }

  loading.value = true;
  errorMsg.value = '';
  result.value = '';

  try {
    const response = await fetch(apiEndpoint, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        taskType: isImageProject.value ? 'image' : 'text',
        prompt: `类型：${promptTopic.value}，要求：${userInput.value}，风格倾向：${activeStyle.value}`,
        style: activeStyle.value
      })
    });

    const data = await response.json();
    if (data.error) {
      errorMsg.value = data.error;
    } else {
      result.value = data.result;
      
      // 自动加入历史记录
      addHistoryRecord(userInput.value, data.result, activeStyle.value);
      
      // 累加免费次数
      const currentUses = parseInt(localStorage.getItem('free_uses') || '0', 10);
      localStorage.setItem('free_uses', (currentUses + 1).toString());
    }
  } catch (err: any) {
    errorMsg.value = '请求接口失败，请检查网络或本地代理服务。';
  } finally {
    loading.value = false;
  }
};

const handleUnlocked = () => {
  showFission.value = false;
  handleGenerate();
};

const copyText = async () => {
  try {
    await navigator.clipboard.writeText(result.value);
    copied.value = true;
    setTimeout(() => {
      copied.value = false;
    }, 2000);
  } catch (err) {
    errorMsg.value = '复制失败，请手动选择复制。';
  }
};
</script>
