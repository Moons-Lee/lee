<template>
  <view class="container">
    <view class="title">用户注册</view>

    <!-- 用户名 -->
    <view class="form-item">
      <input v-model="form.username" placeholder="请输入姓名" class="input" />
    </view>

    <!-- 密码 -->
    <view class="form-item">
      <input v-model="form.password" placeholder="请输入密码" password class="input" />
    </view>

    <!-- 确认密码 -->
    <view class="form-item">
      <input v-model="form.confirmPwd" placeholder="请确认密码" password class="input" />
    </view>

    <!-- 身份证 -->
    <view class="form-item">
      <input v-model="form.idCard" placeholder="请输入身份证号" class="input" />
    </view>

    <!-- 邮箱 -->
    <view class="form-item">
      <input v-model="form.email" placeholder="请输入邮箱" class="input" />
    </view>

    <!-- 性别 -->
    <view class="form-item gender">
      <text>性别：</text>
      <radio-group v-model="form.gender">
        <label><radio value="男" />男</label>
        <label><radio value="女" />女</label>
      </radio-group>
    </view>

    <!-- 注册按钮 -->
    <button 
      type="primary" 
      class="register-btn" 
      @click="register" 
      :loading="loading"
    >
      注册
    </button>
  </view>
</template>

<script>
export default {
  data() {
    return {
      loading: false,
      // 注册表单
      form: {
        username: '',
        password: '',
        confirmPwd: '',
        idCard: '',
        email: '',
        gender: '男'
      }
    }
  },
  methods: {
    // 表单验证
    validateForm() {
      const { username, password, confirmPwd, idCard, email } = this.form
      
      if (!username) {
        uni.showToast({ title: '请输入姓名', icon: 'none' })
        return false
      }
      if (!password) {
        uni.showToast({ title: '请输入密码', icon: 'none' })
        return false
      }
      if (password !== confirmPwd) {
        uni.showToast({ title: '两次密码不一致', icon: 'none' })
        return false
      }
      if (!idCard) {
        uni.showToast({ title: '请输入身份证号', icon: 'none' })
        return false
      }
      if (!email) {
        uni.showToast({ title: '请输入邮箱', icon: 'none' })
        return false
      }
      return true
    },

    // 注册接口请求
    async register() {
      // 1. 验证表单
      if (!this.validateForm()) return

      // 2. 开启加载
      this.loading = true

      try {
        // 3. 发送请求
        const res = await uni.request({
          url: 'http://lsf.hokuai.com/uniapp_register.php', // 换成你的真实接口
          method: 'POST',
          data: {
            name: this.form.username,
            passwd: this.form.password, // 接口字段名：passwd
			passwd1:this.form.confirmPwd,
            idcard: this.form.idCard,
            email: this.form.email,
            sex: this.form.gender
          }
        })

        const data = res.data

        // 4. 判断code=1成功
        if (data.code === 1) {
			uni.showToast({ title: '注册成功' })
			uni.setStorageSync('userInfo', data.data) // 后端返回的用户信息
			uni.setStorageSync('isLogin', true)
			uni.redirectTo({ url: '/pages/bookList/bookList' })
        } else {
          uni.showToast({
            title: data.msg || '注册失败',
            icon: 'none'
          })
        }
      } catch (err) {
        uni.showToast({ title: '网络异常', icon: 'none' })
        console.error(err)
      } finally {
        this.loading = false
      }
    }
  }
}
</script>

<style scoped>
.container { padding: 30rpx; }
.title { font-size: 36rpx; font-weight: bold; text-align: center; margin: 30rpx 0 50rpx; }
.form-item { margin-bottom: 30rpx; }
.input {
  border: 1rpx solid #eee;
  border-radius: 8rpx;
  padding: 20rpx;
  font-size: 28rpx;
}
.gender {
  display: flex;
  align-items: center;
  padding: 10rpx 0;
}
radio-group {
  display: flex;
  gap: 40rpx;
  margin-left: 20rpx;
}
.register-btn { margin-top: 40rpx; }
</style>