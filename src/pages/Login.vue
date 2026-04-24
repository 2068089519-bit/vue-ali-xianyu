<template>
	<div class="loginbox">
		<div class="head">
			<div class="back" @click="comBack">
				<img  src="../assets/images/返回.png" alt="">
			</div>
			<div class="title">账户登录</div>
			<div class="home-btn" @click="goHome">
				<span>首页</span>
			</div>
		</div>
		<div class="loginform">	
			<div class="avatar">
				<img :src="url" alt="" class="avatar-img" @click.stop="addPic">
				<span class="choosephoto" @click.stop="addPic">点击更换头像</span>
   				<input hidden type="file" accept="image/jpeg,image/jpg,image/png" capture="camera" @change="fileInput" >
			</div>
			<div class="inputbox">
				<label class="label">账户</label>
				<input type="text" v-model="username" name="username" placeholder="手机号/会员名/邮箱">
			</div>
			<div class="inputbox">
				<label class="label">登录密码</label>
				<input type="password" name="password" v-model="password" placeholder="请输入密码">
			</div>
			<div class="button">
				<button class="login" @click="gologin">登录</button>
			</div>
			<div class="tips">
				<router-link to="/register" class="register-link">还没有账号？去注册</router-link>
			</div>
			<div class="test-account" v-if="!hasTestAccount">
				<p class="test-title">测试账号（首次登录自动创建）：</p>
				<p class="test-info">用户名：<span class="highlight">xianyu</span></p>
				<p class="test-info">密码：<span class="highlight">123456</span></p>
			</div>
		</div>
	</div>
</template>
<script>
import {mapGetters,mapActions} from 'vuex'
import {Toast,MessageBox} from 'mint-ui'
export default {
	data () {
		return {
			username: '',
			password: '',
			url: './static/avatar.jpg',
			hasTestAccount: false
		}
	},
	computed: mapGetters(['login']),
	mounted () {
		this.initTestAccount()
		let savedUsername = window.localStorage.getItem('username')
		if (savedUsername) {
			this.username = savedUsername
		}
		let savedAvatar = window.localStorage.getItem('useravatar')
		if (savedAvatar) {
			this.url = savedAvatar
		}
	},
	methods: {
		initTestAccount() {
			let users = JSON.parse(window.localStorage.getItem('users') || '[]')
			let testUser = users.find(u => u.username === 'xianyu')
			if (testUser) {
				this.hasTestAccount = true
				return
			}
			
			let defaultUser = {
				id: Date.now(),
				phone: '13800138000',
				username: 'xianyu',
				password: '123456',
				avatar: './static/avatar.jpg',
				createTime: new Date().toISOString()
			}
			
			users.push(defaultUser)
			window.localStorage.setItem('users', JSON.stringify(users))
		},
		comBack () {
            this.$router.push({path: '/'});
            this.$store.dispatch('setCurindex', 0)
		},
		goHome() {
			this.$router.push({path: '/'})
		},
		addPic (e) {
		     let vm = this;
		     let add = document.querySelector('input[type=file]')
		     add.click()
		     return false;
		},
		fileInput (e) {
		     var files = e.target.files
		     console.log(files)
		     if(!files.length) return;
		     this.createImage(files, e);
		},
	   	createImage (files, e) {
		     let vm = this;
		     this.lrz(files[0], { width: 480 }).then(function(rst) {
		      vm.url = rst.base64;
		      return rst;
		     }).always(function() {
		     e.target.value = null;
		     });
		},
		gologin () {
			if(this.username == ''){
				Toast('请输入账户名')
				return
			}
			if(this.password == ''){
				Toast('请输入密码')
				return
			}
			
			let users = JSON.parse(window.localStorage.getItem('users') || '[]')
			
			let foundUser = users.find(u => 
				(u.username === this.username || u.phone === this.username) && 
				u.password === this.password
			)
			
			if (!foundUser) {
				Toast('用户名或密码错误')
				return
			}
			
			window.localStorage.setItem('username', foundUser.username)
			window.localStorage.setItem('password', foundUser.password)
			
			if (this.url && this.url !== './static/avatar.jpg') {
				window.localStorage.setItem('useravatar', this.url)
			} else if (foundUser.avatar) {
				window.localStorage.setItem('useravatar', foundUser.avatar)
			}
			
			this.$store.dispatch('hasLogin')
			
			let obj = {}
			obj.avatar = this.url
			obj.username = foundUser.username
			obj.password = this.password
			this.$store.dispatch('setUsername', foundUser.username)
			this.$store.dispatch('setUserinfo', obj)
			
			Toast({
			  message: '登录成功',
			  duration: 500
			});
			
			setTimeout(()=>{
				this.$router.push({
	                path: '/'
	            })
			},600)
            this.$store.dispatch('setCurindex', 0)
		}
	}
}
</script>
<style scoped>
.loginbox {
	width: 100%;
	height: 100%;
	background-color: #fff;
}
.head {
	margin-top: 1rem;
	display: flex;
	align-items: center;
	height: 4.5rem;
	background-color: #ffda44;
	margin-top: 0;
	padding: 0 1rem;
}
.back img{
	width: 2.5rem;
	height: 2.5rem;
}
.title {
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
.loginform{
	display: block;
	padding: 0 1.5rem;
}
.loginform .avatar{
	width: 100%;
	display: flex;
	align-items: center;
	justify-content: center;
	flex-direction: column;
	margin-top: 3rem;
	margin-bottom: 3rem;
}
.avatar .avatar-img {
	width: 7rem;
	height: 7rem;
	border-radius: 50%;
	margin-bottom: 1rem;
	border: 3px solid #ffda44;
}
.avatar .choosephoto {
	font-size: 1.3rem;
	color: #ffda44;
}
.inputbox {
	border-bottom: 1px solid #f0f0f0;
	margin-bottom: 0.5rem;
	display: flex;
	align-items: center;
	padding: 1.2rem 0;
	box-sizing: border-box;
}
.inputbox .label {
	width: 6rem;
	font-size: 1.4rem;
	font-weight: 600;
	color: #333;
}
.inputbox input {
	flex: 1;
	border: none;
	outline: none;
	font-size: 1.4rem;
	color: #333;
}
.button {
	width: 100%;
	padding: 2rem 0;
	box-sizing: border-box;
}
.button .login {
	width: 100%;
	height: 4.2rem;
	background-color: #ffda44;
	outline: none;
	border: none;
	font-size: 1.6rem;
	color: #333;
	letter-spacing: 4px;
	border-radius: 2.1rem;
	font-weight: 600;
}
.tips {
	text-align: center;
}
.register-link {
	color: #ffda44;
	font-size: 1.3rem;
}
.test-account {
	margin-top: 3rem;
	padding: 1.5rem;
	background-color: #fffbe6;
	border-radius: 8px;
	border: 1px solid #ffe58f;
}
.test-title {
	font-size: 1.3rem;
	color: #333;
	font-weight: 600;
	margin-bottom: 0.8rem;
}
.test-info {
	font-size: 1.2rem;
	color: #666;
	margin-bottom: 0.4rem;
}
.test-info .highlight {
	color: #ffda44;
	font-weight: 600;
}
</style>
