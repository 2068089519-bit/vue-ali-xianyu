<template>
	<div class="register-wrapper">
		<div class="head">
			<div class="back" @click="comBack">
				<img  src="../assets/images/返回.png" alt="">
			</div>
			<div class="title">账户注册</div>
			<div class="home-btn" @click="goHome">
				<span>首页</span>
			</div>
		</div>
		<div class="registerform">	
			<div class="avatar">
				<img :src="url" alt="" @click.stop="addPic" class="avatar-img">
				<span class="choosephoto" @click.stop="addPic">上传头像</span>
   				<input hidden type="file" accept="image/jpeg,image/jpg,image/png" capture="camera" @change="fileInput" >
			</div>
			<div class="inputbox">
				<label class="label">手机号</label>
				<input type="tel" v-model="phone" name="phone" placeholder="请输入手机号">
			</div>
			<div class="inputbox">
				<label class="label">用户名</label>
				<input type="text" v-model="username" name="username" placeholder="请输入用户名">
			</div>
			<div class="inputbox">
				<label class="label">登录密码</label>
				<input type="password" name="password" v-model="password" placeholder="请输入密码（至少6位）">
			</div>
			<div class="inputbox">
				<label class="label">确认密码</label>
				<input type="password" name="repassword" v-model="repassword" placeholder="请再次输入密码">
			</div>
			<div class="button">
				<button class="register" @click="goRegister">注册</button>
			</div>
			<div class="tips">
				<router-link to="/login" class="login-link">已有账号？去登录</router-link>
			</div>
		</div>
	</div>
</template>
<script>
import {mapActions} from 'vuex'
import {Toast, MessageBox} from 'mint-ui'
export default {
	data () {
		return {
			phone: '',
			username: '',
			password: '',
			repassword: '',
			url: './static/avatar.jpg'
		}
	},
	methods: {
		comBack () {
            this.$router.push({path: '/login'})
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
		goRegister () {
			if(this.phone == ''){
				Toast('请输入手机号')
				return
			}
			if(!/^1[3-9]\d{9}$/.test(this.phone)){
				Toast('请输入正确的手机号')
				return
			}
			if(this.username == ''){
				Toast('请输入用户名')
				return
			}
			if(this.password == ''){
				Toast('请输入密码')
				return
			}
			if(this.password.length < 6){
				Toast('密码不能少于6位')
				return
			}
			if(this.repassword == ''){
				Toast('请再次输入密码')
				return
			}
			if(this.password !== this.repassword){
				Toast('两次输入的密码不一致')
				return
			}
			
			let users = JSON.parse(window.localStorage.getItem('users') || '[]')
			
			let existUser = users.find(u => u.phone === this.phone || u.username === this.username)
			if(existUser){
				Toast('该手机号或用户名已注册')
				return
			}
			
			let newUser = {
				id: Date.now(),
				phone: this.phone,
				username: this.username,
				password: this.password,
				avatar: this.url,
				createTime: new Date().toISOString()
			}
			
			users.push(newUser)
			window.localStorage.setItem('users', JSON.stringify(users))
			
			Toast({
			  message: '注册成功，请登录',
			  duration: 1000
			});
			
			setTimeout(()=>{
				this.$router.push({path: '/login'})
			},1000)
		}
	}
}
</script>
<style scoped>
.register-wrapper {
	width: 100%;
	min-height: 100vh;
	background-color: #fff;
}
.head {
	display: flex;
	align-items: center;
	height: 4.5rem;
	background-color: #ffda44;
	margin-top: 0;
	padding: 0 1rem;
	position: fixed;
	top: 0;
	left: 0;
	right: 0;
	z-index: 100;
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
.registerform{
	display: block;
	padding: 0 1.5rem;
	margin-top: 4.5rem;
}
.avatar{
	width: 100%;
	display: flex;
	align-items: center;
	justify-content: center;
	flex-direction: column;
	margin-top: 2rem;
	margin-bottom: 2rem;
}
.avatar-img {
	width: 7rem;
	height: 7rem;
	border-radius: 50%;
	margin-bottom: 1rem;
	border: 3px solid #ffda44;
}
.choosephoto {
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
	width: 8rem;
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
.button .register {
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
.login-link {
	color: #ffda44;
	font-size: 1.3rem;
}
</style>
