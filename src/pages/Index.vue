<template>
	<div class="wrapper">
		<section class="top-navbar">
			<div class="logo">
				<img src="../assets/images/logo.png" alt="闲鱼">
				<span class="app-name">闲鱼</span>
			</div>
			<div class="address-btn" @click="goAddress">
				<span class="location-icon">
					<img src="../assets/images/添加.png" alt="位置">
				</span>
				<span class="address-text">{{ currentAddress || '我的地址' }}</span>
				<span class="arrow">▼</span>
			</div>
			<div class="user-area">
				<template v-if="login">
					<span class="username" @click="goMy">{{ username || '用户' }}</span>
					<span class="divider">|</span>
					<span class="logout-btn" @click="logout">退出</span>
				</template>
				<template v-else>
					<span class="login-btn" @click="goLogin">登录</span>
					<span class="divider">|</span>
					<span class="register-btn" @click="goRegister">注册</span>
				</template>
			</div>
		</section>
		
		<section class="search-section">
			<div class="more-btn" @click="toggleMoreMenu">
				<img src="../assets/images/分类.png" alt="更多">
				<span>更多</span>
			</div>
			<router-link to="/search" class="search-box">
				<img src="../assets/images/search.png" alt="搜索" class="search-icon">
				<input type="search" placeholder="搜索宝贝/鱼塘/用户" readonly>
			</router-link>
		</section>
		
		<div class="more-menu" v-show="showMoreMenu">
			<div class="menu-overlay" @click="toggleMoreMenu"></div>
			<div class="menu-content">
				<div class="menu-item" @click="goMy">
					<img src="../assets/images/my.png" alt="我的">
					<span>我的</span>
				</div>
				<div class="menu-item" @click="goMessage">
					<img src="../assets/images/message.png" alt="消息">
					<span>消息</span>
				</div>
			</div>
		</div>
		
		<div class="block"></div>
		<IndexBanner></IndexBanner>
		<IndexGoods :goodslist="goodslist"></IndexGoods>
		<IndexRecom :typelist="typelist"></IndexRecom>
		<IndexAd :ad="ad"></IndexAd>
		<IndexNav></IndexNav>
		<div class="block"></div>
		<NavBottom ></NavBottom>
	</div>	
</template>
<script>
import NavBottom from '../components/NavBottom'
import IndexBanner from '../components/IndexBanner.vue'
import IndexGoods from '../components/IndexGoods.vue'
import IndexRecom from '../components/IndexRecom.vue'
import IndexAd from '../components/IndexAd.vue'
import IndexNav from '../components/IndexNav.vue'
import {mapActions, mapGetters} from 'vuex'
import {Toast} from 'mint-ui'
export default {
	components: {
		IndexBanner,
		IndexGoods,
		IndexRecom,
		IndexAd,
		IndexNav,
		NavBottom
	},
	data () {
		return {
		 	goodslist: [],
		    typelist: [],
		    ad: [],
		    showMoreMenu: false,
		    currentAddress: ''
		  }
	},
	computed: mapGetters(['login', 'username']),
	mounted () {
		this.$store.dispatch('setCurindex', 0)
		this.$store.dispatch('hasLogin')
		this.loadAddress()
		
		this.axios.get('https://easy-mock.com/mock/593ebbfe8ac26d795feb44f8/index/goodslist')
		        .then((response) => {
		         	this.goodslist = response.data.goodslist
    				console.log(this.goodslist)
	      })
	      .catch(function (error) {
	        console.log(error) 
	      })
		this.axios.get('https://easy-mock.com/mock/593ebbfe8ac26d795feb44f8/index/typelist')
		        .then((response) => {
		         	this.typelist = response.data.typelist
    				console.log(this.typelist)
	      })
	      .catch(function (error) {
	        console.log(error) 
	      })
		this.axios.get('https://easy-mock.com/mock/593ebbfe8ac26d795feb44f8/index/ad')
		        .then((response) => {
		         	this.ad = response.data.ad
    				console.log(this.ad)
	      })
	      .catch(function (error) {
	        console.log(error) 
	      })
	},
	methods: {
		loadAddress() {
			let addresses = JSON.parse(window.localStorage.getItem('addresses') || '[]')
			if (addresses.length > 0) {
				let defaultAddr = addresses.find(a => a.isDefault) || addresses[0]
				this.currentAddress = defaultAddr.site ? defaultAddr.site.join('') : '默认地址'
			}
		},
		toggleMoreMenu() {
			this.showMoreMenu = !this.showMoreMenu
		},
		goAddress() {
			this.$router.push({path: '/addr'})
		},
		goLogin() {
			this.$router.push({path: '/login'})
		},
		goRegister() {
			this.$router.push({path: '/register'})
		},
		goMy() {
			this.showMoreMenu = false
			this.$router.push({path: '/my'})
		},
		goMessage() {
			this.showMoreMenu = false
			if (this.login) {
				this.$router.push({path: '/message'})
			} else {
				Toast('请先登录')
				this.$router.push({path: '/login'})
			}
		},
		logout() {
			window.localStorage.removeItem('username')
			window.localStorage.removeItem('password')
			this.$store.dispatch('noLogin')
			Toast('已退出登录')
		}
	}
}
</script>
<style scoped>
.wrapper{
	width: 100%;
	min-height:70rem;
	position: relative;
	background-color: #f5f5f5;
}
.wrapper .block {
	height: 0.5rem;
	background-color: #f5f5f5;
}
.top-navbar{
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
	width: 2.5rem;
	height: 2.5rem;
}
.logo .app-name {
	font-size: 1.6rem;
	font-weight: 700;
	color: #333;
	margin-left: 0.5rem;
}
.address-btn {
	flex: 1;
	display: flex;
	align-items: center;
	justify-content: center;
	margin: 0 0.5rem;
}
.location-icon img {
	width: 1.2rem;
	height: 1.2rem;
	margin-right: 0.3rem;
}
.address-text {
	font-size: 1.3rem;
	color: #333;
	max-width: 8rem;
	overflow: hidden;
	text-overflow: ellipsis;
	white-space: nowrap;
}
.arrow {
	font-size: 0.8rem;
	color: #666;
	margin-left: 0.3rem;
}
.user-area {
	display: flex;
	align-items: center;
	font-size: 1.2rem;
}
.user-area .username {
	color: #333;
	font-weight: 600;
}
.user-area .login-btn,
.user-area .register-btn,
.user-area .logout-btn {
	color: #333;
	cursor: pointer;
}
.user-area .divider {
	color: #ccaa00;
	margin: 0 0.5rem;
}
.search-section {
	position: fixed;
	top: 4.5rem;
	left: 0;
	right: 0;
	height: 3.8rem;
	background-color: #ffda44;
	display: flex;
	align-items: center;
	padding: 0 0.8rem;
	box-sizing: border-box;
	z-index: 99;
}
.more-btn {
	display: flex;
	flex-direction: column;
	align-items: center;
	margin-right: 0.8rem;
}
.more-btn img {
	width: 1.5rem;
	height: 1.5rem;
}
.more-btn span {
	font-size: 0.9rem;
	color: #333;
	margin-top: 0.2rem;
}
.search-box {
	flex: 1;
	height: 2.8rem;
	display: flex;
	align-items: center;
	border-radius: 1.4rem;
	background-color: #fff;
	padding: 0 1rem;
	box-sizing: border-box;
}
.search-icon {
	width: 1.4rem;
	height: 1.4rem;
	margin-right: 0.5rem;
}
.search-box input {
	flex: 1;
	border: none;
	outline: none;
	font-size: 1.2rem;
	color: #666;
	background: transparent;
}
.more-menu {
	position: fixed;
	top: 0;
	left: 0;
	right: 0;
	bottom: 0;
	z-index: 200;
}
.menu-overlay {
	position: absolute;
	top: 0;
	left: 0;
	right: 0;
	bottom: 0;
	background-color: rgba(0, 0, 0, 0.5);
}
.menu-content {
	position: absolute;
	top: 0;
	left: 0;
	width: 12rem;
	height: 100%;
	background-color: #fff;
	padding: 1rem 0;
}
.menu-item {
	display: flex;
	align-items: center;
	padding: 1rem 1.5rem;
}
.menu-item img {
	width: 1.8rem;
	height: 1.8rem;
	margin-right: 1rem;
}
.menu-item span {
	font-size: 1.4rem;
	color: #333;
}
</style>
