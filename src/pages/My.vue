<template>
	<div class="wrapper">
		<div class="top-navbar">
			<div class="logo">
				<img src="../assets/images/logo.png" alt="闲鱼">
				<span class="app-name">闲鱼</span>
			</div>
			<div class="nav-title">我的</div>
			<div class="home-btn" @click="goHome">
				<span>首页</span>
			</div>
		</div>
		
		<div class="content-area">
			<div class="user-card" v-if="login">
				<div class="user-info">
					<div class="user-avatar">
						<img :src="url || './static/avatar.jpg'" alt="" @click="loadImg">
						<input hidden type="file" accept="image/jpeg,image/jpg,image/png" capture="camera" @change="fileInput" >
					</div>
					<div class="user-desc">
						<div class="username">{{ username || '用户' }}</div>
						<div class="user-tag">闲鱼会员</div>
					</div>
				</div>
				<div class="user-stats">
					<div class="stat-item">
						<span class="num">{{starnum}}</span>
						<span class="numname">被赞</span>
					</div>
					<div class="stat-item">
						<span class="num">{{focusnum}}</span>
						<span class="numname">关注</span>
					</div>
					<div class="stat-item">
						<span class="num">{{fannum}}</span>
						<span class="numname">粉丝</span>
					</div>
				</div>
			</div>
			
			<div class="guest-card" v-else>
				<div class="guest-info">
					<span class="welcome-text">欢迎来到闲鱼</span>
					<button class="login-btn" @click="tologin">登录/注册</button>
				</div>
				<div class="fish-icon"></div>
			</div>
			
			<div class="menu-section">
				<div class="menu-title">我的交易</div>
				<ul class="menu-list">
					<li class="menu-item" @click="fabu">
						<img src="../assets/images/book.png" alt="" class="menu-icon">
						<span class="menu-text">我发布的</span>
						<span class="menu-badge" v-if="login && fabunum > 0">{{fabunum}}</span>
						<span class="arrow">›</span>
					</li>
					<li class="menu-item">
						<img src="../assets/images/发送.png" alt="" class="menu-icon">
						<span class="menu-text">我卖出的</span>
						<span class="menu-badge" v-if="login && sellnum > 0">{{sellnum}}</span>
						<span class="arrow">›</span>
					</li>
					<li class="menu-item" @click="buy">
						<img src="../assets/images/我收到的.png" alt="" class="menu-icon">
						<span class="menu-text">我买到的</span>
						<span class="menu-badge" v-if="login && buynum > 0">{{buynum}}</span>
						<span class="arrow">›</span>
					</li>
					<li class="menu-item">
						<img src="../assets/images/收到评价.png" alt="" class="menu-icon">
						<span class="menu-text">我赞过的</span>
						<span class="menu-badge" v-if="login && likenum > 0">{{likenum}}</span>
						<span class="arrow">›</span>
					</li>
				</ul>
			</div>
			
			<div class="menu-section">
				<div class="menu-title">我的工具</div>
				<ul class="menu-list">
					<li class="menu-item" @click="goAddress">
						<img src="../assets/images/添加.png" alt="" class="menu-icon">
						<span class="menu-text">收货地址</span>
						<span class="arrow">›</span>
					</li>
					<li class="menu-item">
						<img src="../assets/images/拍卖.png" alt="" class="menu-icon">
						<span class="menu-text">我的拍卖</span>
						<span class="arrow">›</span>
					</li>
					<li class="menu-item">
						<img src="../assets/images/撒鱼币.png" alt="" class="menu-icon">
						<span class="menu-text">我的鱼贝</span>
						<span class="menu-badge" v-if="login">{{money}}</span>
						<span class="arrow">›</span>
					</li>
				</ul>
			</div>
			
			<div class="menu-section" v-if="login">
				<div class="menu-title">其他</div>
				<ul class="menu-list">
					<li class="menu-item">
						<img src="../assets/images/爱心_.png" alt="" class="menu-icon">
						<span class="menu-text">我的公益</span>
						<span class="arrow">›</span>
					</li>
					<li class="menu-item">
						<img src="../assets/images/闲鱼.png" alt="" class="menu-icon">
						<span class="menu-text">闲鱼Family</span>
						<span class="arrow">›</span>
					</li>
					<li class="menu-item">
						<img src="../assets/images/帮助.png" alt="" class="menu-icon">
						<span class="menu-text">帮助与反馈</span>
						<span class="arrow">›</span>
					</li>
					<li class="menu-item">
						<img src="../assets/images/设置.png" alt="" class="menu-icon">
						<span class="menu-text">设置</span>
						<span class="arrow">›</span>
					</li>
				</ul>
			</div>
			
			<div class="logout-section" v-if="login">
				<button class="logout-btn" @click="logout">退出登录</button>
			</div>
		</div>
		
		<div class="bottom-block"></div>
		<NavBottom ></NavBottom>
	</div>
</template>
<script>
import {mapGetters,mapActions} from 'vuex'
import {Toast} from 'mint-ui'
import NavBottom from '@/components/NavBottom'
export default {
	components: {
			NavBottom
	},
	data () {
		return {
			url: ''
		}
	},
	mounted () {
		this.$store.dispatch('setCurindex', 4)
		let username = window.localStorage.getItem('username')
		this.$store.dispatch('setUsername', username)
		this.isLogin = this.$store.state.mutation.isLogin
        this.url = window.localStorage.getItem('useravatar') || './static/avatar.jpg'
	},
	computed: mapGetters(['login','starnum','focusnum','fannum','username','fabunum','sellnum','buynum','money','likenum']),
	methods: {
		goHome() {
			this.$router.push({path: '/'})
			this.$store.dispatch('setCurindex', 0)
		},
		goAddress() {
			if (!this.login) {
				Toast('请先登录')
				this.$router.push({path: '/login'})
				return
			}
			this.$router.push({path: '/addr'})
		},
		tologin () {
			this.$router.push({path:'/login'})
		},
		logout () {
			window.localStorage.clear()
			this.$store.dispatch('noLogin')
            this.$router.push({path: '/my'})
		},
		fabu () {
			if(!this.login){
				Toast('请先登录再查看')
			}else{
				this.$router.push({path: '/fabu'})
			}
		},
		buy () {
			if(!this.login){
				Toast('请先登录再查看')
			}else{
				this.$router.push({path: '/order'})
			}
		},
		loadImg () {
		     let vm = this;
		     let add = document.querySelector('input[type=file]')
		     add.click()
		     return false;
		},
		fileInput (e) {
		     var files = e.target.files
		     if(!files.length) return;
		     this.createImage(files, e);
		},
	   	createImage (files, e) {
		     let vm = this;
		     this.lrz(files[0], { width: 480 }).then(function(rst) {
		      vm.url = rst.base64;
		      window.localStorage.setItem('useravatar',vm.url)
		      return rst;
		     }).always(function() {
		     e.target.value = null;
		     });
		}
	}
}
</script>
<style scoped>
.wrapper {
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
	padding-bottom: 6rem;
}
.user-card {
	background: linear-gradient(180deg, #ffda44 0%, #ffe066 100%);
	padding: 1.5rem 1rem;
}
.user-info {
	display: flex;
	align-items: center;
	margin-bottom: 1.2rem;
}
.user-avatar {
	width: 5.5rem;
	height: 5.5rem;
	border-radius: 50%;
	border: 3px solid #fff;
	overflow: hidden;
	background-color: #fff;
}
.user-avatar img {
	width: 100%;
	height: 100%;
	object-fit: cover;
}
.user-desc {
	margin-left: 1.2rem;
}
.username {
	font-size: 1.8rem;
	font-weight: 700;
	color: #333;
	margin-bottom: 0.4rem;
}
.user-tag {
	font-size: 1.1rem;
	color: #666;
	background-color: rgba(255,255,255,0.5);
	padding: 0.2rem 0.6rem;
	border-radius: 1rem;
	display: inline-block;
}
.user-stats {
	display: flex;
	background-color: rgba(255,255,255,0.8);
	border-radius: 12px;
	padding: 1rem;
}
.stat-item {
	flex: 1;
	display: flex;
	flex-direction: column;
	align-items: center;
}
.stat-item .num {
	font-size: 1.8rem;
	font-weight: 700;
	color: #333;
	margin-bottom: 0.3rem;
}
.stat-item .numname {
	font-size: 1.1rem;
	color: #666;
}
.guest-card {
	background: linear-gradient(180deg, #ffda44 0%, #ffe066 100%);
	padding: 2rem 1rem;
	display: flex;
	justify-content: space-between;
	align-items: center;
	position: relative;
	overflow: hidden;
}
.guest-info {
	z-index: 2;
}
.welcome-text {
	font-size: 1.8rem;
	font-weight: 700;
	color: #333;
	display: block;
	margin-bottom: 1rem;
}
.login-btn {
	background-color: #333;
	color: #ffda44;
	font-size: 1.4rem;
	font-weight: 600;
	border: none;
	padding: 0.8rem 2rem;
	border-radius: 2rem;
}
.fish-icon {
	width: 8rem;
	height: 8rem;
	background: url('../assets/images/fish.png') no-repeat;
	background-size: contain;
	opacity: 0.3;
}
.menu-section {
	margin-top: 0.8rem;
	background-color: #fff;
}
.menu-title {
	font-size: 1.2rem;
	color: #999;
	padding: 0.8rem 1rem;
}
.menu-list {
	list-style: none;
}
.menu-item {
	display: flex;
	align-items: center;
	padding: 1.2rem 1rem;
	border-bottom: 1px solid #f5f5f5;
}
.menu-item:last-child {
	border-bottom: none;
}
.menu-icon {
	width: 2rem;
	height: 2rem;
	margin-right: 1rem;
}
.menu-text {
	flex: 1;
	font-size: 1.4rem;
	color: #333;
}
.menu-badge {
	background-color: #ff4d4f;
	color: #fff;
	font-size: 1rem;
	padding: 0.2rem 0.5rem;
	border-radius: 1rem;
	margin-right: 0.5rem;
}
.arrow {
	font-size: 1.5rem;
	color: #ccc;
}
.logout-section {
	padding: 2rem 1rem;
}
.logout-btn {
	width: 100%;
	height: 4rem;
	background-color: #fff;
	border: 1px solid #ff4d4f;
	color: #ff4d4f;
	font-size: 1.5rem;
	border-radius: 2rem;
}
.bottom-block {
	height: 5rem;
}
</style>
