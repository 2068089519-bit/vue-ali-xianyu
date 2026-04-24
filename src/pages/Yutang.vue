<template>
<div class="yutang-wrapper">
	<div class="top-navbar">
		<div class="logo">
			<img src="../assets/images/logo.png" alt="闲鱼">
			<span class="app-name">闲鱼</span>
		</div>
		<div class="nav-title">鱼塘</div>
		<div class="home-btn" @click="goHome">
			<span>首页</span>
		</div>
	</div>
	
	<div class="search-section">
		<div class="search-box">
			<img src="../assets/images/search.png" alt="搜索" class="search-icon">
			<input type="text" placeholder="请输入鱼塘关键字" readonly>
		</div>
	</div>
	
	<div class="content-area">
		<mt-navbar v-model="selected" class="tab-nav">
			<mt-tab-item id="1"><span class="tab-text">新鲜的</span></mt-tab-item>
			<mt-tab-item id="2"><span class="tab-text">附近的</span></mt-tab-item>
		</mt-navbar>
		
		<mt-tab-container class="tab-container" v-model="selected">
			<mt-tab-container-item id="1">
				<div class="goods-list">
					<div class="goods-item" v-for="(data, index) in news" :key="index" @click="buygood(data)">
						<div class="goods-header">
							<img :src="data.avatar" class="avatar" alt="">
							<div class="user-info">
								<p class="username">{{data.name}}</p>
								<p class="time">{{data.time}}</p>
							</div>
							<span class="price">{{data.price}}</span>
						</div>
						<div class="goods-imgbox">
							<img :src="data.img" class="goods-img" alt="">
						</div>
						<div class="goods-detail">
							<p class="desc">{{data.desc}}</p>
						</div>
						<div class="goods-bottom">
							<div class="addr">{{data.add}}</div>
							<div class="kind">{{data.kind}}</div>
							<div class="star" v-if="data.star !== '' ">{{data.star}}</div>
							<div class="browsers" v-if="data.num !== '' ">{{data.num}}人看过</div>
						</div>
					</div>
					
					<div class="recommend-section">
						<h3 class="section-title">你可能感兴趣的鱼塘</h3>
						<div class="recommend-list">
							<div class="recommend-item" v-for="(item, index) in recoms" :key="index">
								<div class="recommend-info">
									<p class="pond-name">{{item.title}}</p>
									<p class="pond-stats">
										<span>发布数 {{item.members}}</span>
										<span>昨日人气 +{{item.num}}</span>
									</p>
									<p class="pond-desc">
										<span class="tag">公告</span>
										<span>{{item.produ}}</span>
									</p>
								</div>
								<div class="recommend-imgs" v-if="item.images && item.images.length">
									<img class="pond-img" v-for="(img, imgIndex) in item.images.slice(0, 3)" :key="imgIndex" :src="img.img" alt="">
								</div>
								<div class="pond-distance">
									距离你{{item.destance}}米
								</div>
							</div>
						</div>
					</div>
				</div>
			</mt-tab-container-item>
			
			<mt-tab-container-item id="2">
				<div class="goods-list">
					<div class="goods-item" v-for="(data, index) in nears" :key="index" @click="buygood(data)">
						<div class="goods-header">
							<img :src="data.avatar" class="avatar" alt="">
							<div class="user-info">
								<p class="username">{{data.name}}</p>
								<p class="time">{{data.time}}</p>
							</div>
							<span class="price">{{data.price}}</span>
						</div>
						<div class="goods-imgbox">
							<img :src="data.img" class="goods-img" alt="">
						</div>
						<div class="goods-detail">
							<p class="desc">{{data.desc}}</p>
						</div>
						<div class="goods-bottom">
							<div class="addr">{{data.add}}</div>
							<div class="kind">{{data.kind}}</div>
						</div>
					</div>
				</div>
			</mt-tab-container-item>
		</mt-tab-container>
	</div>
	
	<div class="bottom-block"></div>
	<NavBottom></NavBottom>
</div>
</template>
<script>
import {mapActions} from 'vuex'
import NavBottom from '@/components/NavBottom'
export default {
	components: {
		NavBottom
	},
	data () {
		return {
			selected: '1',
			news: [
				{
					'id': '1',
					'avatar': './static/1.png',
					'name': 'jxh_0709',
					'time': '12分钟前来过',
					'price': '￥125.10',
					'img': './static/01.png',
					'desc': '小番茄定制2017新款显瘦竖条纹半身裙高腰纽扣开叉雪纺中长款半裙',
					'add': '来自郑州',
					'kind': '鱼塘|网红衣服鱼塘',
					'star': '点赞',
					'num': '15'
				},
				{
					'id': '2',
					'avatar': './static/2.png',
					'name': '糖果xt90',
					'time': '1小时前来过',
					'price': '￥80',
					'img': './static/02.png',
					'desc': '买一送一：欧洲力淑女包，感兴趣的给我留言哟',
					'add': '来自北京',
					'kind': '鱼塘|给闲置的衣服寻找有缘人',
					'star': '',
					'num': ''
				},
				{
					'id': '3',
					'avatar': './static/3.png',
					'name': '流浪在天际',
					'time': '7小时前来过',
					'price': '￥100',
					'img': './static/03.png',
					'desc': '席梦思床垫1.8米x2米 95新，换了乳胶，上门自提',
					'add': '来自南昌',
					'kind': '鱼塘|塘山镇',
					'star': '点赞',
					'num': '2'
				},
				{
					'id': '4',
					'avatar': './static/4.png',
					'name': '万莉佳',
					'time': '8小时前来过',
					'price': '￥80',
					'img': './static/04.png',
					'desc': '绑带细跟真皮凉鞋，清鞋柜，300多买来的，穿过两次，9.5新，34码，鞋跟10厘米左右，鞋子多，便宜处理',
					'add': '来自南昌',
					'kind': '鱼塘|众鑫城上城',
					'star': '',
					'num': ''
				}
			],
			nears: [
				{
					'id': '1',
					'avatar': './static/avatar.jpg',
					'name': '附近用户A',
					'time': '30分钟前来过',
					'price': '￥150',
					'img': './static/cloth.jpg',
					'desc': '全新连衣裙，吊牌都在，尺码不合适转让',
					'add': '距离500米',
					'kind': '鱼塘|附近闲置'
				},
				{
					'id': '2',
					'avatar': './static/avatar.jpg',
					'name': '附近用户B',
					'time': '2小时前来过',
					'price': '￥200',
					'img': './static/computer.jpg',
					'desc': '95新笔记本电脑，办公游戏都没问题',
					'add': '距离1公里',
					'kind': '鱼塘|附近闲置'
				}
			],
			recoms: [
				{
					'title': '长江学院鱼塘',
					'members': 393,
					'num': 16,
					'produ': '想要宝贝置顶的可以私聊我',
					'destance': 291,
					'images': [
						{'img': './static/img1.png'},
						{'img': './static/img2.png'},
						{'img': './static/img3.png'}
					]
				},
				{
					'title': '华瑞锦城鱼塘',
					'members': 60,
					'num': 3,
					'produ': '[专治各种疑问]鱼塘是什么？',
					'destance': 319,
					'images': [
						{'img': './static/img4.png'},
						{'img': './static/img5.png'},
						{'img': './static/img6.png'}
					]
				},
				{
					'title': '范家新村鱼塘',
					'members': 91,
					'num': 6,
					'produ': '想要宝贝置顶的可以私聊我',
					'destance': 418,
					'images': [
						{'img': './static/img7.png'},
						{'img': './static/img8.png'},
						{'img': './static/img9.png'}
					]
				}
			]
		}
	},
	mounted() {
		this.$store.dispatch('setCurindex', 1)
		document.documentElement.scrollTop = document.body.scrollTop = 0
	},
	methods: {
		goHome() {
			this.$router.push({path: '/'})
			this.$store.dispatch('setCurindex', 0)
		},
		buygood (data) {
			this.$store.dispatch('setNews', data)
			this.$router.push({path: '/buy'})
		}
	}
}
</script>
<style scoped>
.yutang-wrapper{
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
.search-section {
	position: fixed;
	top: 4.5rem;
	left: 0;
	right: 0;
	padding: 0.8rem 1rem;
	background-color: #ffda44;
	z-index: 99;
}
.search-box {
	width: 100%;
	height: 3rem;
	display: flex;
	align-items: center;
	border-radius: 1.5rem;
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
.content-area {
	margin-top: 8.5rem;
}
.tab-nav {
	background-color: #fff;
	position: sticky;
	top: 8.5rem;
	z-index: 10;
}
.tab-text {
	font-size: 1.4rem;
}
.mint-navbar .mint-tab-item.is-selected {
	border-bottom: 0.3rem solid #ffda44;
	color: #ffda44;
	margin-bottom: -0.3rem;
}
.tab-container {
	background-color: #f5f5f5;
}
.goods-list {
	padding: 0.8rem;
}
.goods-item {
	background-color: #fff;
	border-radius: 8px;
	margin-bottom: 0.8rem;
	overflow: hidden;
	padding: 1rem;
}
.goods-header {
	display: flex;
	align-items: center;
	margin-bottom: 0.8rem;
}
.avatar {
	width: 3rem;
	height: 3rem;
	border-radius: 50%;
}
.user-info {
	flex: 1;
	margin-left: 0.8rem;
}
.username {
	font-size: 1.4rem;
	color: #333;
	font-weight: 600;
	margin-bottom: 0.2rem;
}
.time {
	font-size: 1.1rem;
	color: #999;
}
.price {
	font-size: 1.5rem;
	color: #ff4d4f;
	font-weight: 700;
}
.goods-imgbox {
	width: 100%;
	height: 18rem;
	border-radius: 6px;
	overflow: hidden;
	margin-bottom: 0.8rem;
}
.goods-img {
	width: 100%;
	height: 100%;
	object-fit: cover;
}
.goods-detail {
	margin-bottom: 0.8rem;
}
.desc {
	font-size: 1.3rem;
	color: #333;
	line-height: 1.6;
	font-weight: 500;
}
.goods-bottom {
	display: flex;
	align-items: center;
	flex-wrap: wrap;
	color: #999;
	font-size: 1.1rem;
	padding-top: 0.5rem;
	border-top: 1px solid #f5f5f5;
}
.goods-bottom .addr {
	margin-right: 0.8rem;
}
.goods-bottom .kind {
	margin-right: 0.8rem;
	color: #ffda44;
}
.goods-bottom .star {
	color: #666;
	margin-right: 0.5rem;
}
.goods-bottom .browsers {
	color: #999;
}
.recommend-section {
	margin-top: 1rem;
}
.section-title {
	font-size: 1.5rem;
	font-weight: 700;
	color: #333;
	margin-bottom: 1rem;
	padding-left: 0.5rem;
	border-left: 3px solid #ffda44;
}
.recommend-list {
	display: flex;
	overflow-x: auto;
	padding-bottom: 0.5rem;
}
.recommend-item {
	width: 22rem;
	flex-shrink: 0;
	margin-right: 1rem;
	background-color: #fff;
	border-radius: 8px;
	padding: 1rem;
}
.recommend-info {
	margin-bottom: 0.8rem;
}
.pond-name {
	font-size: 1.4rem;
	font-weight: 600;
	color: #333;
	margin-bottom: 0.5rem;
}
.pond-stats {
	font-size: 1.1rem;
	color: #666;
	margin-bottom: 0.5rem;
}
.pond-stats span {
	margin-right: 1rem;
}
.pond-desc {
	display: flex;
	align-items: center;
	font-size: 1.1rem;
	color: #999;
}
.tag {
	background-color: #e6f7ff;
	color: #1890ff;
	font-size: 1rem;
	padding: 0.1rem 0.4rem;
	border-radius: 2px;
	margin-right: 0.5rem;
}
.recommend-imgs {
	display: flex;
	margin-bottom: 0.8rem;
}
.pond-img {
	width: 6rem;
	height: 4.5rem;
	margin-right: 0.5rem;
	border-radius: 4px;
	object-fit: cover;
}
.pond-distance {
	text-align: center;
	font-size: 1.1rem;
	color: #999;
	padding-top: 0.8rem;
	border-top: 1px solid #f5f5f5;
	background: url('../assets/images/add.png') no-repeat;
	background-position: 30% 50%;
	background-size: 12px 12px;
}
.bottom-block {
	height: 5rem;
}
</style>
