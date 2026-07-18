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
          placeholder="请输入需要进行二创修改的原始文案（例如：我是一家烧烤店老板，欢迎大家来尝尝我们的新品）..."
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

    <!-- 生成结果卡片 -->
    <section v-if="result || loading" class="glass-card">
      <div class="result-header">
        <span class="result-title">生成结果</span>
        <div class="button-actions">
          <button v-if="result && !isImageProject" class="icon-btn" @click="copyText">
            {{ copied ? '已复制' : '复制文案' }}
          </button>
          <a v-if="result && isImageProject" :href="result" target="_blank" download class="icon-btn" style="text-decoration: none;">
            查看原图
          </a>
        </div>
      </div>

      <!-- 加载中骨架屏 -->
      <div v-if="loading" class="skeleton">
        <div class="skeleton-line" style="width: 80%"></div>
        <div class="skeleton-line" style="width: 95%"></div>
        <div class="skeleton-line" style="width: 60%"></div>
      </div>

      <!-- 渲染结果 -->
      <div v-else-if="result">
        <img v-if="isImageProject" :src="result" alt="Generated visual" class="image-output" />
        <div v-else class="output-content">{{ result }}</div>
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
        <div class="modal-text-content">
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
        <div class="modal-text-content">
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
import { ref, computed } from 'vue';
import UserTicker from './components/UserTicker.vue';
import FissionModal from './components/FissionModal.vue';
import appConfig from './config.json';

// 读取动态配置文件配置
const appTitle = ref(appConfig.title || 'AI微应用');
const wechatId = ref(appConfig.wechatId || 'ai_wuxian_xyz');
const promptTopic = ref(appConfig.promptTopic || '');

const userInput = ref('');
const loading = ref(ref(false).value);
const errorMsg = ref('');
const result = ref('');
const copied = ref(false);
const showFission = ref(false);
const showPrivacy = ref(false);
const showTerms = ref(false);
const showContact = ref(false);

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
      { label: 'AI写作', value: 'AI写作，一键写文章' },
      { label: 'AI续写', value: 'AI续写 开头一句话，灵感无限延续' },
      { label: '关键词写作', value: '关键词写文章，快速写文章' },
      { label: '文章润色', value: '文章润色，高水准文章' },
      { label: '标题生成', value: '标题生成，批量标题' },
      { label: '震惊体标题', value: '震惊体标题，爆文标题助手' },
      { label: '爆款标题', value: '快速生成爆款标题' },
      { label: '链接改写', value: '短视频链接改写，链接生成文案' },
      { label: '知乎回答', value: '知乎-高赞回答1，生成高赞回答' },
      { label: '短小说创作', value: '短小说创作，AI写小说' },
      { label: '抖音短剧', value: '抖音短剧生成器，一键生成抖音短剧，翻译成中文' },
    ];
  }
});

const activeStyle = ref(styleOptions.value[0].value);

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
