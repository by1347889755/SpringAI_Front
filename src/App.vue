<template>
  <div class="app-container">
    <!-- 头部标题 -->
    <header class="header">
      <h1> AI 对话助手</h1>
    </header>

    <!-- 对话内容区域 -->
    <main class="chat-container" ref="chatRef">
      <div
          v-for="(msg, index) in messageList"
          :key="index"
          :class="['message', msg.isUser ? 'user-message' : 'ai-message']"
      >
        {{ msg.content }}
      </div>
    </main>

    <!-- 输入提交区域 -->
    <footer class="input-container">
      <form @submit.prevent="handleSubmit" class="input-form">
        <textarea
            v-model.trim="userInput"
            @keydown="handleKeyDown"
            placeholder="请输入你的问题...（Shift+Enter 换行）"
            required
            autocomplete="off"
            :disabled="isLoading"
        ></textarea>
        <button type="submit" class="submit-btn" :disabled="isLoading">
          <template v-if="isLoading">
            <div class="loading"></div>
          </template>
          <template v-else>
            发送
          </template>
        </button>
      </form>
    </footer>
  </div>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue';

// 对话消息列表（{ content: 内容, isUser: 是否是用户消息 }）
const messageList = ref([
  { content: '你好！我是 AI 助手，有什么可以帮你的？', isUser: false }
]);
// 用户输入内容
const userInput = ref('');
// 加载状态（防止重复提交）
const isLoading = ref(false);
// 聊天容器引用（用于自动滚动）
const chatRef = ref(null);

// 监听消息列表变化，自动滚动到最新消息
watch(messageList, () => {
  scrollToBottom();
}, { deep: true });

// 页面加载完成后滚动到底部
onMounted(() => {
  scrollToBottom();
});

// 自动滚动到底部函数
const scrollToBottom = () => {
  if (chatRef.value) {
    chatRef.value.scrollTop = chatRef.value.scrollHeight;
  }
};

// 模拟 AI 回复（实际项目替换为后端接口请求）
const getAiResponse = async (userText) => {
  // 模拟接口延迟
  await new Promise(resolve => setTimeout(resolve, 1000));

  // 模拟回复（真实场景替换为 fetch/axios 调用后端）
  const mockResponses = [
    `感谢你的提问！你说的是「${userText}」对吗？这是模拟的 AI 回复～`,
    `已收到你的消息：${userText}，实际项目中会返回真实的 AI 解答`,
    `针对「${userText}」，我的回复如下：这是基于 Vue 3 开发的对话演示`,
    `好的，我理解你的需求了！后续可对接 Spring AI 后端获取真实回复`
  ];
  return mockResponses[Math.floor(Math.random() * mockResponses.length)];
};

// 提交表单（发送消息）
const handleSubmit = async () => {
  const content = userInput.value.trim();
  if (!content || isLoading.value) return;

  // 1. 添加用户消息到列表
  messageList.value.push({ content, isUser: true });
  userInput.value = ''; // 清空输入框
  isLoading.value = true; // 开启加载状态

  try {
    // 2. 调用 AI 回复接口
    const aiContent = await getAiResponse(content);
    // 3. 添加 AI 回复到列表
    messageList.value.push({ content: aiContent, isUser: false });
  } catch (error) {
    messageList.value.push({ content: '抱歉，获取回复失败，请稍后再试～', isUser: false });
    console.error('AI 回复错误：', error);
  } finally {
    isLoading.value = false; // 关闭加载状态
  }
};

// 键盘事件：Enter 提交，Shift+Enter 换行
const handleKeyDown = (e) => {
  if (e.key === 'Enter' && !e.shiftKey) {
    e.preventDefault(); // 阻止默认换行
    handleSubmit();
  }
};
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Microsoft YaHei", sans-serif;
}

.app-container {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  background-color: #f5f7fa;
}

/* 头部样式 */
.header {
  background-color: #2d3748;
  color: white;
  padding: 16px;
  text-align: center;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.header h1 {
  font-size: 1.2rem;
  font-weight: 600;
}

/* 聊天容器样式 */
.chat-container {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
  max-width: 1200px;
  width: 100%;
  margin: 0 auto;
}

/* 消息气泡样式 */
.message {
  margin-bottom: 16px;
  max-width: 80%;
  line-height: 1.6;
  padding: 12px 16px;
  border-radius: 18px;
  word-wrap: break-word;
}

/* 用户消息（居右） */
.user-message {
  background-color: #4299e1;
  color: white;
  margin-left: auto;
  border-bottom-right-radius: 4px;
}

/* AI 消息（居左） */
.ai-message {
  background-color: white;
  color: #333;
  margin-right: auto;
  border-bottom-left-radius: 4px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

/* 输入区域样式 */
.input-container {
  background-color: white;
  padding: 16px;
  box-shadow: 0 -2px 4px rgba(0, 0, 0, 0.05);
  max-width: 1200px;
  width: 100%;
  margin: 0 auto;
}

.input-form {
  display: flex;
  gap: 10px;
  align-items: flex-end;
}

.input-form textarea {
  flex: 1;
  padding: 12px 16px;
  border: 1px solid #e2e8f0;
  border-radius: 24px;
  font-size: 1rem;
  outline: none;
  resize: none;
  min-height: 60px;
  max-height: 200px;
  transition: border-color 0.3s;
}

.input-form textarea:focus {
  border-color: #4299e1;
  box-shadow: 0 0 0 2px rgba(66, 153, 225, 0.1);
}

.submit-btn {
  background-color: #4299e1;
  color: white;
  border: none;
  border-radius: 24px;
  padding: 0 24px;
  height: 44px;
  font-size: 1rem;
  cursor: pointer;
  transition: background-color 0.3s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.submit-btn:hover {
  background-color: #3182ce;
}

.submit-btn:disabled {
  background-color: #a0aec0;
  cursor: not-allowed;
}

/* 加载动画 */
.loading {
  width: 20px;
  height: 20px;
  border: 3px solid rgba(255, 255, 255, 0.3);
  border-radius: 50%;
  border-top-color: white;
  animation: spin 1s ease-in-out infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

/* 响应式适配（手机端） */
@media (max-width: 768px) {
  .chat-container {
    padding: 15px;
  }

  .input-container {
    padding: 12px;
  }

  .message {
    max-width: 90%;
  }

  .submit-btn {
    padding: 0 18px;
  }
}
</style>
