<template>
  <view class="container">
	  
	   <view class="refresh-box">
	        <button class="refresh-btn" @click="getBookList" :loading="loading" style="position: fixed;font-size:10px;top: 50%;width:25px;height:70px;z-index:99;right:0;text-align: center;">
	          刷新
	        </button>
	      </view>

    <!-- 加载提示 -->
    <view class="loading" v-if="loading">加载中...</view>

    <!-- 图书列表 -->
    <view class="book-item" v-for="item in bookList" :key="item.id">
      <!-- 图书缩略图 -->
     <!-- <image class="book-cover" src="/static/book.jpeg" mode="aspectFill"></image>-->

      <!-- 图书信息 -->
      <view class="book-info">
        <view class="book-name">书名：{{ item.bname }}</view>
        <view class="book-type">类别：{{ item.sname }}</view>
        <view class="book-price">价格：{{ item.price }} 元</view>
        <view class="book-num" :class="{ zero: item.num == 0 }">
          剩余：{{ item.num == 0 ? '无货' : item.num + '本' }}
        </view>

        <!-- 按钮组 -->
        <view class="btn-group">
          <button class="btn preview" @click="previewBook(item)">预览</button>
		  
		  <button
		    v-if="item.jieyue !== 1"
		    class="btn borrow"
		    :class="{ disabled: item.num == 0 }"
		    :disabled="item.num == 0"
		    @click="borrowBook(item)"
		  >
		    {{ item.num == 0 ? '已借完' : '借书' }}
		  </button>
		  <button  class="btn borrow" @click="guihuan_borrowBook(item)" style='background: red;' v-else>
		     {{ item.guihuan == 0 ? '归还' : '等待审核' }}
		  </button>
        </view>
      </view>
    </view>

    <!-- 退出登录 -->
    <button class="logout-btn" @click="logout">退出登录</button>
  </view>
</template>

<script>
export default {
  data() {
    return {
      loading: false,
      bookList: [] // 接口返回的图书列表
    }
  },

  onLoad() {
    // 登录校验
    const isLogin = uni.getStorageSync('isLogin')
    if (!isLogin) {
      uni.redirectTo({ url: '/pages/login/login' })
      return
    }
    // 获取图书列表
    this.getBookList()
  },

  methods: {
    // ======================
    // 1. 获取图书列表接口
    // ======================
    async getBookList() {
      this.loading = true
      try {
		  const userInfo = uni.getStorageSync('userInfo')
        const res = await uni.request({
          url: 'http://lsf.hokuai.com/uniapp_getBookList.php?user='+userInfo.name, // 换成你的真实接口
          method: 'GET'
        })

        const data = res.data
        if (data.code === 1) {
          // 接口返回 list 赋值给 bookList
          this.bookList = data.data || []
        } else {
          uni.showToast({ title: '获取图书失败', icon: 'none' })
        }
      } catch (err) {
        uni.showToast({ title: '网络异常', icon: 'none' })
        console.error('图书列表接口异常：', err)
      } finally {
        this.loading = false
      }
    },

    // ======================
    // 2. 预览图书（简介）
    // ======================
    previewBook(item) {
      uni.showModal({
        title: '图书详情',
        content: `
书名：${item.bname}
类别：${item.sname}
价格：${item.price}元
剩余：${item.num}本
简介：${item.synopsis}
        `.trim(),
        showCancel: false
      })
    },

    // ======================
    // 3. 借书按钮
    // ======================
    async borrowBook(item) {
          // 校验库存
          if (item.num <= 0) {
            uni.showToast({ title: '该书已借完', icon: 'none' })
            return
          }
    
          // 获取当前登录用户ID（后端需要知道谁借的）
          const userInfo = uni.getStorageSync('userInfo')
          if (!userInfo) {
            uni.showToast({ title: '请先登录', icon: 'none' })
            uni.redirectTo({ url: '/pages/login/login' })
            return
          }
    
          // 确认借阅
          uni.showModal({
            title: '确认借阅',
            content: `确定借阅《${item.bname}》吗？`,
            success: async (res) => {
              if (!res.confirm) return
    
              try {
                // 调用借阅接口
                const resApi = await uni.request({
                  url: 'http://lsf.hokuai.com/uniapp_borrowBook.php', // 你的借阅接口
                  method: 'POST',
                  data: {
                    ID: item.id,       // 图书ID
                    name: userInfo.name    // 用户ID（必须传）
                  }
                })
    
                const data = resApi.data
                if (data.code === 1) {
                  uni.showToast({ title: '借阅成功' })
                  // 前端数量 -1，实时更新
                  item.num--
				  item.jieyue=1
				  item.guihuan=0
                } else {
                  uni.showToast({
                    title: data.msg || '借阅失败',
                    icon: 'none'
                  })
                }
              } catch (err) {
                uni.showToast({ title: '网络异常', icon: 'none' })
                console.error('借阅接口异常：', err)
              }
            }
          })
        },

 // ======================
    // 3. 借书按钮
    // ======================
    async guihuan_borrowBook(item) {
    
          // 获取当前登录用户ID（后端需要知道谁借的）
          const userInfo = uni.getStorageSync('userInfo')
          if (!userInfo) {
            uni.showToast({ title: '请先登录', icon: 'none' })
            uni.redirectTo({ url: '/pages/login/login' })
            return
          }
    
          // 确认借阅
          uni.showModal({
            title: '确认归还',
            content: `确定归还《${item.bname}》吗？`,
            success: async (res) => {
              if (!res.confirm) return
    
              try {
                // 调用借阅接口
                const resApi = await uni.request({
                  url: 'http://lsf.hokuai.com/uniapp_borrowBook.php', // 你的借阅接口
                  method: 'POST',
                  data: {
                    ID: item.id,       // 图书ID
                    name: userInfo.name,    // 用户ID（必须传）
					type: 1
                  }
                })
    
                const data = resApi.data
                if (data.code === 1) {
                  uni.showToast({ title: '归还成功，等待管理员确认' })
				  item.guihuan=1
                } else {
                  uni.showToast({
                    title: data.msg || '归还失败',
                    icon: 'none'
                  })
                }
              } catch (err) {
                uni.showToast({ title: '网络异常', icon: 'none' })
                console.error('借阅接口异常：', err)
              }
            }
          })
        },
    // ======================
    // 4. 退出登录
    // ======================
    logout() {
      uni.removeStorageSync('userInfo')
      uni.setStorageSync('isLogin', false)
      uni.showToast({ title: '退出成功' })
      setTimeout(() => {
        uni.redirectTo({ url: '/pages/login/login' })
      }, 1000)
    }
  }
}
</script>

<style scoped>
.container {
  padding: 20rpx;
  background: #f5f5f5;
  min-height: 100vh;
}

.loading {
  text-align: center;
  padding: 30rpx;
  color: #666;
}

/* 图书卡片 */
.book-item {
  display: flex;
  background: #fff;
  border-radius: 12rpx;
  padding: 24rpx;
  margin-bottom: 20rpx;
  box-shadow: 0 2rpx 10rpx rgba(0, 0, 0, 0.05);
}

/* 缩略图 */
.book-cover {
  width: 160rpx;
  height: 220rpx;
  border-radius: 8rpx;
  background: #f4f4f4;
  flex-shrink: 0;
}

/* 信息区 */
.book-info {
  flex: 1;
  margin-left: 24rpx;
  display: flex;
  flex-direction: column;
  gap: 8rpx;
}

.book-name {
  font-size: 32rpx;
  font-weight: bold;
  color: #333;
}

.book-type,
.book-price {
  font-size: 26rpx;
  color: #666;
}

.book-num {
  font-size: 26rpx;
  color: #09b400;
}
.book-num.zero {
  color: #f56c6c;
}

/* 按钮 */
.btn-group {
  display: flex;
  gap: 20rpx;
  margin-top: 16rpx;
}

.btn {
  flex: 1;
  font-size: 26rpx;
  line-height: 60rpx;
  padding: 0;
  border-radius: 8rpx;
}

.preview {
  background: #e8f3ff;
  color: #409eff;
  border: 1rpx solid #409eff;
}

.borrow {
  background: #409eff;
  color: #fff;
}
.borrow.disabled {
  background: #ccc;
  color: #fff;
}

.logout-btn {
  margin-top: 40rpx;
  background: #f56c6c;
  color: #fff;
}
.refresh-box {
  display: flex;
  justify-content: flex-end;
  
}
.refresh-btn {
  font-size: 26rpx;
  padding: 10rpx 5rpx;
  background: #989898;
  color: #fff;
  border-radius: 6rpx;
}
</style>