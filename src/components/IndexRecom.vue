<template>
	<div class="typewrap">
		<div class="section-header">
			<h3 class="section-title">新鲜的</h3>
			<span class="more-link" @click="goMore">查看更多 ></span>
		</div>
		<ul class="typelist">
			<li v-for="(data, index) in displayList" :key="index" @click="goDetail(data)">
	          <div class="item">
	          	<div class="img-wrapper">
	            	<img :src="data.src" class="typelist-img">
	            </div>
	            <div class="text">
	            	<p class="typelist-title">{{data.title}}</p>
	            	<p class="typelist-desc">{{data.desc}}</p>
	            	<p class="typelist-price" v-if="data.price">{{data.price}}</p>
	            </div>
	          </div>
	    	</li>    
		</ul>
	</div>
</template>
<script>
import {Toast} from 'mint-ui'
	export default {
		props: {
       	 typelist: {
       	 	type: Array
       	 }
       },
       data() {
       		return {
       			defaultList: [
       				{
       					id: 1,
       					title: '汉服',
       					desc: '古风服饰精选',
       					price: '¥199起',
       					src: './static/hanfu.png'
       				},
       				{
       					id: 2,
       					title: 'JK制服',
       					desc: '学院风穿搭',
       					price: '¥128起',
       					src: './static/jk.png'
       				},
       				{
       					id: 3,
       					title: '奢侈品',
       					desc: '大牌正品保障',
       					price: '¥999起',
       					src: './static/奢侈品.jpg'
       				},
       				{
       					id: 4,
       					title: '宠物',
       					desc: '萌宠领养专区',
       					price: '免费领养',
       					src: './static/pet.png'
       				},
       				{
       					id: 5,
       					title: '手机',
       					desc: '二手手机交易',
       					price: '¥599起',
       					src: './static/手机.png'
       				},
       				{
       					id: 6,
       					title: '电脑',
       					desc: '数码产品优选',
       					price: '¥1299起',
       					src: './static/computer.jpg'
       				},
       				{
       					id: 7,
       					title: '古琴',
       					desc: '古典乐器收藏',
       					price: '¥2999起',
       					src: './static/古琴.jpg'
       				},
       				{
       					id: 8,
       					title: '民族服饰',
       					desc: '特色服装展示',
       					price: '¥299起',
       					src: './static/minzu.png'
       				}
       			]
       		}
       },
       computed: {
       		displayList() {
       			if (this.typelist && this.typelist.length > 0) {
       				return this.typelist
       			}
       			return this.defaultList
       		}
       },
       methods: {
       		goMore() {
       			Toast('查看更多功能开发中')
       		},
       		goDetail(item) {
       			Toast(`查看: ${item.title}`)
       		}
       }
	}
</script>
<style scoped>
*{
	margin: 0;
	padding: 0;
}
ul,li{
	list-style: none;
}
.item{
	text-decoration: none;
	display: flex;
	flex-direction: column;
}
.text{
	text-align: left;
	margin-top: 0.6rem;
}

.typewrap{
	background-color: #fff;
	padding: 1.2rem;
	margin-top: 0.8rem;
	box-shadow: 0 2px 8px rgba(0,0,0,0.05);
}
.section-header {
	display: flex;
	align-items: center;
	justify-content: space-between;
	margin-bottom: 1.2rem;
}
.section-title {
	font-size: 1.6rem;
	font-weight: 700;
	color: #333;
	padding-left: 0.6rem;
	border-left: 3px solid #ffda44;
}
.more-link {
	font-size: 1.2rem;
	color: #999;
	background-color: #fafafa;
	padding: 0.4rem 0.8rem;
	border-radius: 1rem;
}
.typelist{
    width: 100%;
    height: auto;
    overflow: hidden;
    display: flex;
    flex-wrap: wrap;
}
.typelist li{
    position: relative;
    width: 23.5%;
    margin-right: 2%;
    margin-bottom: 1rem;
    box-sizing: border-box;
    transition: all 0.3s ease;
}
.typelist li:active {
    transform: scale(0.98);
}
.typelist li:nth-of-type(4n) {
	margin-right: 0;
}
.img-wrapper {
	width: 100%;
	padding-top: 100%;
	position: relative;
	border-radius: 12px;
	overflow: hidden;
	background-color: #f5f5f5;
	box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}
.typelist-img{
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
}
.typelist-title{
    font-size: 1.25rem;
    color: #333;
    font-weight: 600;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}
.typelist-desc{
    color: #999;
    font-size: 1rem;
    margin-top: 0.2rem;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}
.typelist-price {
	color: #ff4d4f;
	font-size: 1.2rem;
	font-weight: 600;
	margin-top: 0.3rem;
}
</style>
