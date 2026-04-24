<template>
	<div class="wrapper">
		<section class="top-navbar">
			<div class="logo">
				<img src="../assets/images/logo.png" alt="闲鱼">
				<span class="app-name">闲鱼</span>
			</div>
			<div class="address-btn" @click="toggleAddressMenu">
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
				<div class="menu-header">
					<span class="menu-title">更多功能</span>
				</div>
				<div class="menu-item" @click="goMy">
					<img src="../assets/images/my.png" alt="我的">
					<span>我的</span>
				</div>
				<div class="menu-item" @click="goMessage">
					<img src="../assets/images/message.png" alt="消息">
					<span>消息</span>
				</div>
				<div class="menu-item" @click="goAddress">
					<img src="../assets/images/添加.png" alt="地址管理">
					<span>地址管理</span>
				</div>
				<div class="menu-item" @click="goCategory">
					<img src="../assets/images/分类.png" alt="分类">
					<span>商品分类</span>
				</div>
			</div>
		</div>
		
		<div class="address-menu" v-show="showAddressMenu">
			<div class="menu-overlay" @click="toggleAddressMenu"></div>
			<div class="address-content">
				<div class="address-header">
					<span class="address-title">选择地址</span>
					<span class="manage-btn" @click="goAddress">管理</span>
				</div>
				<div class="address-item" v-for="(addr, index) in addresses" :key="index" @click="selectAddress(addr)">
					<div class="addr-info">
						<span class="addr-name">{{ addr.name }}</span>
						<span class="addr-tel">{{ addr.tel }}</span>
					</div>
					<div class="addr-detail">
						<span v-if="addr.site && addr.site.length">{{ addr.site.join('') }}</span>
						{{ addr.detail }}
					</div>
					<span class="default-tag" v-if="addr.isDefault">默认</span>
				</div>
				<div class="no-address" v-if="addresses.length === 0">
					<p>暂无地址</p>
					<button class="add-address-btn" @click="goAddress">添加地址</button>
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
		    showAddressMenu: false,
		    currentAddress: '',
		    addresses: []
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
			this.addresses = addresses
			if (addresses.length > 0) {
				let defaultAddr = addresses.find(a => a.isDefault) || addresses[0]
				this.currentAddress = defaultAddr.site ? defaultAddr.site.join('') : '默认地址'
			}
		},
		toggleMoreMenu() {
			this.showMoreMenu = !this.showMoreMenu
			if (this.showMoreMenu) {
				this.showAddressMenu = false
			}
		},
		toggleAddressMenu() {
			this.showAddressMenu = !this.showAddressMenu
			if (this.showAddressMenu) {
				this.showMoreMenu = false
			}
		},
		selectAddress(addr) {
			this.currentAddress = addr.site ? addr.site.join('') : addr.detail
			this.showAddressMenu = false
		},
		goAddress() {
			this.showMoreMenu = false
			this.showAddressMenu = false
			this.$router.push({path: '/addr'})
		},
		goCategory() {
			this.showMoreMenu = false
			this.$router.push({path: '/category'})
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
	background-color: #f0f0f0;
}
.wrapper .block {
	height: 0.8rem;
	background-color: #f0f0f0;
}
.top-navbar{
	width: 100%;
	height: 4.5rem;
	background: linear-gradient(135deg, #ffda44 0%, #ffcc00 100%);
	z-index: 100;
	position: fixed;
	top: 0;
	display: flex;
	align-items: center;
	padding: 0 1rem;
	box-sizing: border-box;
	box-shadow: 0 2px 8px rgba(0,0,0,0.1);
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
	background-color: rgba(255,255,255,0.3);
	border-radius: 1.5rem;
	padding: 0.4rem 0.8rem;
	transition: all 0.3s ease;
}
.address-btn:active {
	background-color: rgba(255,255,255,0.5);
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
	font-weight: 500;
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
	color: rgba(0,0,0,0.2);
	margin: 0 0.5rem;
}
.search-section {
	position: fixed;
	top: 4.5rem;
	left: 0;
	right: 0;
	height: 3.8rem;
	background: linear-gradient(135deg, #ffda44 0%, #ffcc00 100%);
	display: flex;
	align-items: center;
	padding: 0 0.8rem;
	box-sizing: border-box;
	z-index: 99;
	padding-bottom: 0.6rem;
}
.more-btn {
	display: flex;
	flex-direction: column;
	align-items: center;
	margin-right: 0.8rem;
	background-color: rgba(255,255,255,0.3);
	border-radius: 0.6rem;
	padding: 0.3rem 0.5rem;
	transition: all 0.3s ease;
}
.more-btn:active {
	background-color: rgba(255,255,255,0.5);
}
.more-btn img {
	width: 1.5rem;
	height: 1.5rem;
}
.more-btn span {
	font-size: 0.9rem;
	color: #333;
	margin-top: 0.2rem;
	font-weight: 500;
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
	box-shadow: 0 2px 8px rgba(0,0,0,0.1);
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
	width: 16rem;
	height: 100%;
	background: linear-gradient(180deg, #fff 0%, #f8f8f8 100%);
	padding: 0;
	box-shadow: 4px 0 20px rgba(0,0,0,0.15);
}
.menu-header {
	padding: 1.5rem 1.5rem 1rem;
	border-bottom: 1px solid #eee;
	background: linear-gradient(135deg, #ffda44 0%, #ffcc00 100%);
}
.menu-title {
	font-size: 1.5rem;
	font-weight: 600;
	color: #333;
}
.menu-item {
	display: flex;
	align-items: center;
	padding: 1.2rem 1.5rem;
	transition: all 0.3s ease;
	border-bottom: 1px solid #f0f0f0;
}
.menu-item:active {
	background-color: rgba(255,218,68,0.1);
}
.menu-item img {
	width: 2rem;
	height: 2rem;
	margin-right: 1rem;
}
.menu-item span {
	font-size: 1.4rem;
	color: #333;
	font-weight: 500;
}
.address-menu {
	position: fixed;
	top: 0;
	left: 0;
	right: 0;
	bottom: 0;
	z-index: 200;
}
.address-content {
	position: absolute;
	top: 0;
	left: 0;
	right: 0;
	background-color: #fff;
	border-radius: 0 0 1.5rem 1.5rem;
	max-height: 60vh;
	overflow-y: auto;
	box-shadow: 0 8px 32px rgba(0,0,0,0.15);
}
.address-header {
	display: flex;
	align-items: center;
	justify-content: space-between;
	padding: 1.2rem 1.5rem;
	border-bottom: 1px solid #f0f0f0;
	background: linear-gradient(135deg, #ffda44 0%, #ffcc00 100%);
}
.address-title {
	font-size: 1.5rem;
	font-weight: 600;
	color: #333;
}
.manage-btn {
	font-size: 1.3rem;
	color: #333;
	font-weight: 500;
	background-color: rgba(255,255,255,0.5);
	padding: 0.4rem 1rem;
	border-radius: 1rem;
}
.address-item {
	padding: 1.2rem 1.5rem;
	border-bottom: 1px solid #f0f0f0;
	position: relative;
	transition: all 0.3s ease;
}
.address-item:active {
	background-color: rgba(255,218,68,0.1);
}
.addr-info {
	display: flex;
	align-items: center;
	margin-bottom: 0.5rem;
}
.addr-name {
	font-size: 1.5rem;
	font-weight: 600;
	color: #333;
	margin-right: 1rem;
}
.addr-tel {
	font-size: 1.3rem;
	color: #666;
}
.addr-detail {
	font-size: 1.3rem;
	color: #666;
	line-height: 1.5;
	margin-right: 4rem;
}
.address-item .default-tag {
	position: absolute;
	top: 1.2rem;
	right: 1.5rem;
	background: linear-gradient(135deg, #ffda44 0%, #ffcc00 100%);
	color: #333;
	font-size: 1rem;
	padding: 0.2rem 0.6rem;
	border-radius: 0.3rem;
	font-weight: 500;
}
.no-address {
	padding: 3rem 1.5rem;
	text-align: center;
}
.no-address p {
	font-size: 1.4rem;
	color: #999;
	margin-bottom: 1.5rem;
}
.add-address-btn {
	background: linear-gradient(135deg, #ffda44 0%, #ffcc00 100%);
	color: #333;
	border: none;
	padding: 0.8rem 2rem;
	border-radius: 1.5rem;
	font-size: 1.4rem;
	font-weight: 500;
}
</style>
