<template>
  <view class="container">
    <view class="title">图书管理系统</view>

    <view class="form-item">
      <input v-model="username" placeholder="请输入姓名" class="input" />
    </view>

    <view class="form-item">
      <input v-model="passwd" placeholder="请输入密码" password class="input" />
    </view>

    <button type="primary" class="login-btn" @click="login" :loading="loading">登录</button>
    <view class="register-text" @click="goRegister">没有账号？去注册</view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      username: '',
      passwd: '',
      loading: false // 登录加载状态
    }
  },
  methods: {
    // 登录 —— 对接后端接口
    async login() {
      // 1. 校验输入
      if (!this.username || !this.passwd) {
        uni.showToast({ title: '请输入账号密码', icon: 'none' })
        return
      }

      // 2. 开启加载状态
      this.loading = true

      try {
        // 3. 请求后端接口
        const res = await uni.request({
          url: 'http://lsf.hokuai.com/uniapp_login.php', // 替换成你的真实接口URL
          method: 'POST',
          data: {
            name: this.username,
            passwd: this.passwd
          }
        })

        // 4. 获取接口返回数据
        const data = res.data

        // 5. 判断 code=1 登录成功
        if (data.code === 1) {
          uni.showToast({ title: '登录成功' })

          // 保存用户信息到本地（标记登录状态）
          uni.setStorageSync('userInfo', data.data) // 后端返回的用户信息
          uni.setStorageSync('isLogin', true)
			uni.redirectTo({ url: '/pages/bookList/bookList' })
         
        } else {
          // 登录失败
          uni.showToast({
            title: data.msg || '登录失败，账号或密码错误',
            icon: 'none'
          })
        }
      } catch (err) {
        uni.showToast({ title: '网络异常，请重试', icon: 'none' })
        console.error('登录接口异常：', err)
      } finally {
        this.loading = false
      }
    },

    // 去注册
    goRegister() {
      uni.navigateTo({ url: '/pages/register/register' })
    }
  }
}
</script>

<style scoped>
.container { padding: 40rpx 30rpx; }
.title { font-size: 40rpx; font-weight: bold; text-align: center; margin: 60rpx 0 80rpx; }
.form-item { margin-bottom: 30rpx; }
.input { border: 1rpx solid #eee; border-radius: 8rpx; padding: 20rpx; font-size: 30rpx; }
.login-btn { margin-top: 40rpx; }
.register-text { text-align: center; color: #409EFF; margin-top: 30rpx; }
</style>