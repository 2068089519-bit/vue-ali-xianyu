<template>
	<div class="wrapper">
		<div class="top-navbar">
			<div class="logo">
				<img src="../assets/images/logo.png" alt="闲鱼">
				<span class="app-name">闲鱼</span>
			</div>
			<div class="nav-title">消息</div>
			<div class="home-btn" @click="goHome">
				<span>首页</span>
			</div>
		</div>
		
		<div class="content-area">
			<router-link to="/info" class="message-item" v-if="login">
				<div class="item-left">
					<div class="avatar-wrap">
						<img src="../assets/images/通知.png" alt="" class="avatar">
					</div>
				</div>
				<div class="item-right">
					<p class="name">系统通知</p>
					<div class="desc-row">
						<p class="detail">闲鱼奇葩说，U CAN U BIBI</p>
						<span class="time">18小时前</span>
					</div>
				</div>
				<span class="badge" v-if="hasUnread">3</span>
			</router-link>
			
			<div class="message-item" v-if="login">
				<div class="item-left">
					<div class="avatar-wrap">
						<img src="../assets/images/server.png" alt="" class="avatar">
					</div>
				</div>
				<div class="item-right">
					<p class="name">闲鱼客服</p>
					<div class="desc-row">
						<p class="detail">欢迎使用闲鱼，有任何问题请联系我们</p>
						<span class="time">昨天</span>
					</div>
				</div>
			</div>
			
			<div class="empty-tip" v-else>
				<img src="../assets/images/message.png" alt="">
				<p>请先登录查看消息</p>
				<button class="login-btn" @click="tologin">去登录</button>
			</div>
		</div>
		
		<div class="bottom-block"></div>
		<NavBottom ></NavBottom>
	</div>
</template>
<script>
import NavBottom from '@/components/NavBottom'
import {mapGetters, mapActions} from 'vuex'
import {Toast} from 'mint-ui'
	export default {
		components: {
			NavBottom
		},
		data() {
			return {
				hasUnread: true
			}
		},
		computed: mapGetters(['login']),
		mounted() {
			this.$store.dispatch('setCurindex', 3)
		},
		methods: {
			goHome() {
				this.$router.push({path: '/'})
				this.$store.dispatch('setCurindex', 0)
			},
			tologin() {
				this.$router.push({path: '/login'})
			}
		}
	}
</script>
<style scoped>
.wrapper{
	width: 100%;
	min-height: 100vh;
	background-color: #f5f5f5;
}
.top-navbar {
	width: 100%;
	height: 4.5rem;
	background-color: #ffda44;
	z-index: 100;
	position: fixed;
	top: 0;
	display: flex;
	align-items: center;
	padding: 0 1rem;
	box-sizing: border-box;
}
.logo {
	display: flex;
	align-items: center;
}
.logo img {
	width: 2.2rem;
	height: 2.2rem;
}
.logo .app-name {
	font-size: 1.4rem;
	font-weight: 700;
	color: #333;
	margin-left: 0.4rem;
}
.nav-title {
	flex: 1;
	text-align: center;
	font-size: 1.6rem;
	font-weight: 700;
	color: #333;
}
.home-btn {
	color: #333;
	font-size: 1.3rem;
}
.content-area {
	margin-top: 4.5rem;
	padding: 0.5rem;
}
.message-item {
	display: flex;
	align-items: center;
	background-color: #fff;
	padding: 1rem;
	border-radius: 8px;
	margin-bottom: 0.5rem;
	position: relative;
}
.item-left {
	margin-right: 1rem;
}
.avatar-wrap {
	width: 4rem;
	height: 4rem;
	border-radius: 50%;
	background-color: #ffda44;
	display: flex;
	align-items: center;
	justify-content: center;
	overflow: hidden;
}
.avatar {
	width: 2.5rem;
	height: 2.5rem;
}
.item-right {
	flex: 1;
}
.name {
	font-size: 1.5rem;
	font-weight: 600;
	color: #333;
	margin-bottom: 0.4rem;
}
.desc-row {
	display: flex;
	align-items: center;
}
.detail {
	flex: 1;
	font-size: 1.2rem;
	color: #999;
	overflow: hidden;
	text-overflow: ellipsis;
	white-space: nowrap;
}
.time {
	font-size: 1.1rem;
	color: #ccc;
	margin-left: 0.5rem;
}
.badge {
	position: absolute;
	top: 0.8rem;
	right: 1rem;
	background-color: #ff4d4f;
	color: #fff;
	font-size: 1rem;
	min-width: 1.5rem;
	height: 1.5rem;
	line-height: 1.5rem;
	text-align: center;
	border-radius: 0.75rem;
	padding: 0 0.3rem;
}
.empty-tip {
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
	padding: 6rem 2rem;
}
.empty-tip img {
	width: 6rem;
	height: 6rem;
	opacity: 0.5;
	margin-bottom: 1.5rem;
}
.empty-tip p {
	font-size: 1.4rem;
	color: #999;
	margin-bottom: 1.5rem;
}
.login-btn {
	background-color: #ffda44;
	color: #333;
	font-size: 1.4rem;
	font-weight: 600;
	border: none;
	padding: 0.8rem 2.5rem;
	border-radius: 2rem;
}
.bottom-block {
	height: 5rem;
}
</style>
