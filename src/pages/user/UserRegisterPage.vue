<template>
  <div id="userRegisterPage">
    <h1 class="title">
      用户中心注册
    </h1>
    <a-form
      style="max-width: 480px;margin: 0 auto"
      :model="formData"
      label-align="left"
      :label-col = "{span:4}"
      :wrapper-col="{span:20}"
      @finish="handleSubmit"
    >
      <a-form-item
        label="用户账号"
        name="userAccount"
        :rules="[{ required: true, message: '请输入账号' }]"
        label-align="right"
      >
        <a-input
          v-model:value="formData.userAccount"
          placeholder="请输入账号"
          size="large"
        >
          <template #prefix>
            <UserOutlined class="site-form-item-icon" />
          </template>
        </a-input>
      </a-form-item>

      <a-form-item
        label="用户密码"
        name="userPassword"
        :rules="[
          { required: true, message: '请输入密码!' },
          { min: 8,message: '密码不少于8位'},
          ]"
        label-align="right"
      >
        <a-input-password
          v-model:value="formData.userPassword"
          placeholder="请输入密码"
          size="large"
        >
          <template #prefix>
            <LockOutlined class="site-form-item-icon" />
          </template>
        </a-input-password>
      </a-form-item>

      <a-form-item
        label="确认密码"
        name="checkPassword"
        :rules="[
          { required: true, message: '请确认密码!' },
          { min: 8,message: '密码不少于8位'},
          ]"
        label-align="right"
      >
        <a-input-password
          v-model:value="formData.checkPassword"
          placeholder="请确认密码"
          size="large"
        >
          <template #prefix>
            <LockOutlined class="site-form-item-icon" />
          </template>
        </a-input-password>
      </a-form-item>

      <a-form-item :wrapper-col="{span:20,offset:4}">
        <div class="tips">
          已有账号？
          <RouterLink to="/user/login">去登录</RouterLink>
        </div>
      </a-form-item>
      <a-form-item
        :wrapper-col="{span:20,offset:4}"
      >
        <a-button
          :disabled="isDisabled"
          type="primary"
          html-type="submit"
          class="login-form-button"
          size="large"
          block
        >
          注册
        </a-button>
      </a-form-item>
    </a-form>
  </div>

</template>
<script lang="ts" setup>
import { reactive, computed } from 'vue';
import { UserOutlined, LockOutlined } from '@ant-design/icons-vue';
import { useRouter } from 'vue-router'
import { useLoginUserScore } from '@/store/user.ts'
import { userLogin, userRegister } from '@/api/api.ts'
import { message } from 'ant-design-vue'

const router = useRouter()

const formData = reactive({
  userAccount:"",
  userPassword:"",
  checkPassword:""
})

const handleSubmit = async () => {
  if (formData.checkPassword !== formData.userPassword) {
    message.error("两次密码不一致")
    return
  }
  const res = await userRegister(formData)
  if (res.data.code === 0 && res.data.data) {
    message.success("注册成功")
    router.push({
      path: '/user/login',
      replace: true,
    })
  } else {
    message.error("注册失败")
  }
}

const isDisabled = computed(() => {
  return !(formData.userAccount && formData.userPassword && formData.checkPassword && formData.userPassword);
})


</script>
<style scoped>
.title {
  text-align: center;
  margin-bottom: 16px;
}
.tips {
  margin-bottom: 16px;
  color: #bbb;
  font-size: 13px;
  text-align: right;
}
</style>