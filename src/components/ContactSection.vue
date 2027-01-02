<script setup lang="ts">
import { reactive, ref } from 'vue'
import { school } from '../data/site'

type Status = 'idle' | 'sending' | 'success' | 'error'

const PHONE_RE = /^1[3-9]\d{9}$/
const EMAIL_RE = /^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/

const form = reactive({ name: '', phone: '', email: '', message: '' })
const status = ref<Status>('idle')
const noticeMsg = ref('')

const nameInput = ref<HTMLInputElement | null>(null)
const phoneInput = ref<HTMLInputElement | null>(null)
const emailInput = ref<HTMLInputElement | null>(null)
const messageInput = ref<HTMLTextAreaElement | null>(null)

function clearNotice() {
  if (noticeMsg.value) {
    noticeMsg.value = ''
    if (status.value === 'error') status.value = 'idle'
  }
}

function validate(): boolean {
  if (!form.name.trim()) {
    noticeMsg.value = '请先填写您的姓名'
    nameInput.value?.focus()
    return false
  }
  if (!PHONE_RE.test(form.phone.trim())) {
    noticeMsg.value = '请填写正确的 11 位中国大陆手机号'
    phoneInput.value?.focus()
    return false
  }
  if (!EMAIL_RE.test(form.email.trim())) {
    noticeMsg.value = '请填写有效的邮箱地址（需包含 @ 和域名）'
    emailInput.value?.focus()
    return false
  }
  if (form.message.trim().length < 5) {
    noticeMsg.value = '咨询内容请至少填写 5 个字'
    messageInput.value?.focus()
    return false
  }
  return true
}

function onPhoneInput(e: Event) {
  const el = e.target as HTMLInputElement
  const digits = el.value.replace(/\D/g, '').slice(0, 11)
  form.phone = digits
  el.value = digits
  clearNotice()
}

async function submit() {
  if (!validate()) {
    status.value = 'error'
    return
  }

  status.value = 'sending'
  noticeMsg.value = ''
  try {
    const res = await fetch('/api/contact', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form),
    })
    const data = await res.json().catch(() => ({}))
    if (!res.ok) throw new Error(data.error || '提交失败，请稍后重试')
    status.value = 'success'
    Object.assign(form, { name: '', phone: '', email: '', message: '' })
  } catch (e) {
    status.value = 'error'
    noticeMsg.value = e instanceof Error ? e.message : '提交失败，请稍后重试'
  }
}
</script>

<template>
  <section id="contact" class="section contact">
    <div class="container contact__grid">
      <div v-reveal>
        <p class="contact__eyebrow">06 &nbsp;联系我们</p>
        <h2 class="contact__title">对专业感兴趣？</h2>
        <p class="contact__desc">欢迎联系我们，了解培养方向、课程内容、实践环境与报考信息。</p>

        <dl class="contact__info">
          <div>
            <dt>地址</dt>
            <dd>{{ school.address }}<br />{{ school.name }}</dd>
          </div>
          <div>
            <dt>电话</dt>
            <dd>
              <a :href="`tel:${school.phone}`">{{ school.phone }}</a>
            </dd>
          </div>
          <div>
            <dt>邮箱</dt>
            <dd>
              <a :href="`mailto:${school.email}`">{{ school.email }}</a>
            </dd>
          </div>
        </dl>
      </div>

      <form v-reveal class="form" novalidate @submit.prevent="submit">
        <label class="field">
          <span>姓名</span>
          <input
            ref="nameInput"
            v-model.trim="form.name"
            required
            name="name"
            autocomplete="name"
            maxlength="80"
            placeholder="例如：张同学"
            @input="clearNotice"
          />
        </label>
        <label class="field">
          <span>手机号</span>
          <input
            ref="phoneInput"
            :value="form.phone"
            required
            type="tel"
            inputmode="numeric"
            name="phone"
            autocomplete="tel"
            maxlength="11"
            placeholder="例如：13800138000"
            @input="onPhoneInput"
          />
        </label>
        <label class="field field--wide">
          <span>邮箱</span>
          <input
            ref="emailInput"
            v-model.trim="form.email"
            required
            type="email"
            name="email"
            autocomplete="email"
            maxlength="160"
            placeholder="例如：example@qq.com"
            @input="clearNotice"
          />
        </label>
        <label class="field field--wide">
          <span>咨询内容</span>
          <textarea
            ref="messageInput"
            v-model.trim="form.message"
            required
            name="message"
            rows="5"
            maxlength="1800"
            placeholder="例如：想了解招生分数线、课程难度或就业情况"
            @input="clearNotice"
          />
        </label>

        <div class="form__foot field--wide">
          <button type="submit" class="btn btn--primary" :disabled="status === 'sending'">
            {{ status === 'sending' ? '发送中…' : '发送留言' }}
          </button>
          <p v-if="status === 'success'" class="form__msg form__msg--ok" role="status">
            留言已发送，我们会尽快与您联系。
          </p>
          <p v-else-if="noticeMsg" class="form__msg form__msg--tip" role="alert">
            {{ noticeMsg }}
          </p>
        </div>
      </form>
    </div>
  </section>
</template>

<style scoped>
.contact {
  background: var(--navy);
  color: #cbd5e1;
}

.contact__grid {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 80px;
}

.contact__eyebrow {
  margin-bottom: 20px;
  color: #93b4ff;
  font-size: 14px;
  font-weight: 500;
  letter-spacing: 0.08em;
}

.contact__title {
  color: #fff;
  font-size: clamp(28px, 4vw, 40px);
  font-weight: 600;
  line-height: 1.3;
}

.contact__desc {
  margin-top: 20px;
  color: #94a3b8;
  font-size: 17px;
}

.contact__info {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin-top: 48px;
}

.contact__info div {
  display: grid;
  grid-template-columns: 56px 1fr;
  padding-top: 20px;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.contact__info dt {
  color: #64748b;
  font-size: 14px;
  line-height: 1.75rem;
}

.contact__info dd {
  color: #e2e8f0;
}

.contact__info a:hover {
  color: #fff;
  text-decoration: underline;
}

.form {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  padding: 40px;
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.field {
  display: flex;
  flex-direction: column;
  gap: 8px;
  font-size: 14px;
  color: #94a3b8;
}

.field--wide {
  grid-column: 1 / -1;
}

.field input,
.field textarea {
  width: 100%;
  padding: 12px 14px;
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.04);
  color: #fff;
  font-size: 15px;
  transition: border-color 0.2s, background-color 0.2s;
}

.field textarea {
  resize: vertical;
  min-height: 120px;
}

.field input::placeholder,
.field textarea::placeholder {
  color: rgba(148, 163, 184, 0.55);
}

.field input:focus,
.field textarea:focus {
  outline: none;
  border-color: #6b8cff;
  background: rgba(255, 255, 255, 0.07);
}

.form__foot {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 16px;
  margin-top: 4px;
}

.form__foot .btn {
  min-width: 140px;
}

.form__msg {
  font-size: 14px;
}

.form__msg--ok {
  color: #86efac;
}

.form__msg--tip {
  color: #93b4ff;
}

@media (max-width: 900px) {
  .contact__grid {
    grid-template-columns: 1fr;
    gap: 48px;
  }
}

@media (max-width: 560px) {
  .form {
    grid-template-columns: 1fr;
    padding: 24px;
  }

  .form__foot .btn {
    width: 100%;
  }
}
</style>
