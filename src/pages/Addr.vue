<template>
	<div class="addr-wrapper">
		<div class="head">
			<div class="back" @click="goBack">
				<img  src="../assets/images/返回.png" alt="">
			</div>
			<div class="title">收货地址</div>
			<div class="home-btn" @click="goHome">
				<span>首页</span>
			</div>
		</div>
		
		<div class="address-list" v-if="addresses.length > 0">
			<div class="address-item" v-for="(addr, index) in addresses" :key="index">
				<div class="addr-content" @click="editAddress(addr, index)">
					<div class="addr-header">
						<span class="name">{{ addr.name }}</span>
						<span class="tel">{{ addr.tel }}</span>
						<span class="default-tag" v-if="addr.isDefault">默认</span>
					</div>
					<div class="addr-detail">
						<span v-if="addr.site && addr.site.length">{{ addr.site.join('') }}</span>
						{{ addr.detail }}
					</div>
				</div>
				<div class="addr-actions">
					<label class="default-radio" @click="setDefault(index)">
						<input type="radio" :checked="addr.isDefault" @change="setDefault(index)">
						<span>设为默认</span>
					</label>
					<div class="action-btn" @click="deleteAddr(index)">
						<img src="../assets/images/删除.png" alt="">
						<span>删除</span>
					</div>
				</div>
			</div>
		</div>
		
		<div class="empty-tip" v-else>
			<img src="../assets/images/server.png" alt="">
			<p>暂无收货地址</p>
			<p class="sub-tip">点击下方按钮添加新地址</p>
		</div>
		
		<div class="add-btn-wrapper">
			<button class="add-btn" @click="showAddForm = true">+ 新建地址</button>
		</div>
		
		<div class="addr-form-modal" v-show="showAddForm || showEditForm">
			<div class="modal-overlay" @click="closeForm"></div>
			<div class="modal-content">
				<div class="modal-head">
					<span class="modal-title">{{ showAddForm ? '添加新地址' : '编辑地址' }}</span>
					<span class="close-btn" @click="closeForm">×</span>
				</div>
				<div class="addrform">
					<div class="set">
						<label class="label">收货人</label>
						<input type="text" v-model="formData.name" placeholder="请输入收货人姓名">
					</div>
					<div class="set">
						<label class="label">联系电话</label>
						<input type="tel" v-model="formData.tel" placeholder="请输入手机号">
					</div>
					<div class="set setadd">
						<label class="label">所在地区</label>
						<region-picker 
						  auto
						  :province.sync="formData.region.province" 
						  :city.sync="formData.region.city"
						  :district.sync="formData.region.district"
						  @onchange="onRegionChange">
						</region-picker>
					</div>
					<div class="set settext">
						<textarea v-model="formData.detail" placeholder="详细地址（街道、楼牌号等）" rows="3"></textarea>
					</div>
					<div class="set-default">
						<label class="default-check">
							<input type="checkbox" v-model="formData.isDefault">
							<span>设为默认地址</span>
						</label>
					</div>
				</div>
				<div class="form-actions">
					<button class="cancel-btn" @click="closeForm">取消</button>
					<button class="save-btn" @click="saveAddress">保存</button>
				</div>
			</div>
		</div>
	</div>
</template>
<script>
import {Toast, MessageBox} from 'mint-ui'
export default {
	data () {
		return {
			addresses: [],
			showAddForm: false,
			showEditForm: false,
			editIndex: -1,
			formData: {
				name: '',
				tel: '',
				region: {},
				detail: '',
				site: [],
				isDefault: false
			}
		}
	},
	mounted () {
		this.loadAddresses()
	},
	methods: {
		loadAddresses() {
			let addrs = JSON.parse(window.localStorage.getItem('addresses') || '[]')
			this.addresses = addrs
		},
		goBack() {
			this.$router.go(-1)
		},
		goHome() {
			this.$router.push({path: '/'})
		},
		onRegionChange(e) {
			this.formData.site = [e.province, e.city, e.district]
		},
		showAddAddress() {
			this.formData = {
				name: '',
				tel: '',
				region: {},
				detail: '',
				site: [],
				isDefault: false
			}
			this.showAddForm = true
		},
		editAddress(addr, index) {
			this.editIndex = index
			this.formData = Object.assign({}, addr, {
				region: {
					province: addr.site ? addr.site[0] : '',
					city: addr.site ? addr.site[1] : '',
					district: addr.site ? addr.site[2] : ''
				}
			})
			this.showEditForm = true
		},
		closeForm() {
			this.showAddForm = false
			this.showEditForm = false
			this.editIndex = -1
		},
		setDefault(index) {
			this.addresses.forEach((addr, i) => {
				addr.isDefault = (i === index)
			})
			this.saveToStorage()
		},
		deleteAddr(index) {
			MessageBox.confirm('确定要删除该地址吗？').then(() => {
				this.addresses.splice(index, 1)
				this.saveToStorage()
				Toast('删除成功')
			}).catch(() => {})
		},
		saveAddress() {
			if (!this.formData.name) {
				Toast('请输入收货人姓名')
				return
			}
			if (!this.formData.tel) {
				Toast('请输入联系电话')
				return
			}
			if (!/^1[3-9]\d{9}$/.test(this.formData.tel)) {
				Toast('请输入正确的手机号')
				return
			}
			if (!this.formData.site || this.formData.site.length === 0) {
				Toast('请选择所在地区')
				return
			}
			if (!this.formData.detail) {
				Toast('请输入详细地址')
				return
			}
			
			let addr = {
				name: this.formData.name,
				tel: this.formData.tel,
				site: this.formData.site,
				detail: this.formData.detail,
				isDefault: this.formData.isDefault
			}
			
			if (this.formData.isDefault) {
				this.addresses.forEach(a => {
					a.isDefault = false
				})
			}
			
			if (this.showAddForm) {
				if (this.addresses.length === 0) {
					addr.isDefault = true
				}
				this.addresses.push(addr)
			} else {
				this.addresses[this.editIndex] = addr
			}
			
			this.saveToStorage()
			Toast('保存成功')
			this.closeForm()
		},
		saveToStorage() {
			window.localStorage.setItem('addresses', JSON.stringify(this.addresses))
		}
	}
}
</script>
<style scoped>
.addr-wrapper {
	width: 100%;
	min-height: 100vh;
	background-color: #f5f5f5;
	padding-bottom: 6rem;
	box-sizing: border-box;
}
.head {
	display: flex;
	align-items: center;
	height: 4.5rem;
	background-color: #ffda44;
	position: fixed;
	top: 0;
	left: 0;
	right: 0;
	z-index: 100;
	padding: 0 1rem;
}
.back img {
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
.address-list {
	margin-top: 4.5rem;
	padding: 0.8rem;
}
.address-item {
	background-color: #fff;
	border-radius: 8px;
	margin-bottom: 0.8rem;
	padding: 1rem;
	box-shadow: 0 2px 8px rgba(0,0,0,0.05);
}
.addr-content {
	padding-bottom: 0.8rem;
	border-bottom: 1px solid #f0f0f0;
}
.addr-header {
	display: flex;
	align-items: center;
	margin-bottom: 0.6rem;
}
.addr-header .name {
	font-size: 1.5rem;
	font-weight: 600;
	color: #333;
	margin-right: 1rem;
}
.addr-header .tel {
	font-size: 1.3rem;
	color: #666;
}
.addr-header .default-tag {
	margin-left: auto;
	background-color: #ffda44;
	color: #333;
	font-size: 1rem;
	padding: 0.2rem 0.6rem;
	border-radius: 4px;
}
.addr-detail {
	font-size: 1.3rem;
	color: #666;
	line-height: 1.6;
}
.addr-actions {
	display: flex;
	align-items: center;
	padding-top: 0.8rem;
}
.default-radio {
	display: flex;
	align-items: center;
	font-size: 1.2rem;
	color: #666;
}
.default-radio input {
	margin-right: 0.4rem;
}
.action-btn {
	margin-left: auto;
	display: flex;
	align-items: center;
	font-size: 1.2rem;
	color: #999;
}
.action-btn img {
	width: 1.4rem;
	height: 1.4rem;
	margin-right: 0.3rem;
}
.empty-tip {
	margin-top: 4.5rem;
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
	padding: 4rem 2rem;
}
.empty-tip img {
	width: 8rem;
	height: 8rem;
	opacity: 0.5;
	margin-bottom: 1.5rem;
}
.empty-tip p {
	font-size: 1.4rem;
	color: #999;
}
.empty-tip .sub-tip {
	font-size: 1.2rem;
	margin-top: 0.5rem;
}
.add-btn-wrapper {
	position: fixed;
	bottom: 0;
	left: 0;
	right: 0;
	padding: 1rem;
	background-color: #fff;
	box-shadow: 0 -2px 10px rgba(0,0,0,0.05);
}
.add-btn {
	width: 100%;
	height: 4rem;
	background-color: #ffda44;
	border: none;
	border-radius: 2rem;
	font-size: 1.5rem;
	color: #333;
	font-weight: 600;
}
.addr-form-modal {
	position: fixed;
	top: 0;
	left: 0;
	right: 0;
	bottom: 0;
	z-index: 200;
}
.modal-overlay {
	position: absolute;
	top: 0;
	left: 0;
	right: 0;
	bottom: 0;
	background-color: rgba(0,0,0,0.5);
}
.modal-content {
	position: absolute;
	bottom: 0;
	left: 0;
	right: 0;
	background-color: #fff;
	border-radius: 16px 16px 0 0;
	max-height: 80vh;
	overflow-y: auto;
}
.modal-head {
	display: flex;
	align-items: center;
	padding: 1.2rem 1.5rem;
	border-bottom: 1px solid #f0f0f0;
}
.modal-title {
	flex: 1;
	font-size: 1.6rem;
	font-weight: 600;
	color: #333;
}
.close-btn {
	font-size: 2.5rem;
	color: #999;
	line-height: 1;
}
.addrform {
	padding: 1rem 1.5rem;
}
.set {
	display: flex;
	align-items: center;
	padding: 1.2rem 0;
	border-bottom: 1px solid #f5f5f5;
}
.set .label {
	width: 7rem;
	font-size: 1.4rem;
	color: #333;
	font-weight: 500;
}
.set input {
	flex: 1;
	border: none;
	outline: none;
	font-size: 1.4rem;
	color: #333;
}
.setadd {
	height: auto;
	flex-direction: column;
	align-items: flex-start;
}
.setadd .label {
	margin-bottom: 0.8rem;
}
.region-picker {
	width: 100%;
	display: flex;
	flex-direction: column;
	line-height: 2;
}
.settext {
	height: auto;
	flex-direction: column;
	align-items: flex-start;
	border-bottom: none;
}
.settext textarea {
	width: 100%;
	border: none;
	outline: none;
	font-size: 1.4rem;
	color: #333;
	resize: none;
	line-height: 1.6;
}
.set-default {
	padding: 1rem 0;
	display: flex;
	align-items: center;
}
.default-check {
	display: flex;
	align-items: center;
	font-size: 1.3rem;
	color: #666;
}
.default-check input {
	margin-right: 0.6rem;
}
.form-actions {
	display: flex;
	padding: 1rem 1.5rem 2rem;
}
.cancel-btn, .save-btn {
	flex: 1;
	height: 4rem;
	border: none;
	border-radius: 2rem;
	font-size: 1.5rem;
	font-weight: 500;
}
.cancel-btn {
	background-color: #f5f5f5;
	color: #666;
	margin-right: 1rem;
}
.save-btn {
	background-color: #ffda44;
	color: #333;
}
</style>
