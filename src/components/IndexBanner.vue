<template>
<div class="banner">
	<mt-swipe :auto="4000" :show-indicators="true">
      <mt-swipe-item v-for="(item, index) in banner" :key="index">
        <img :src="item.src" :alt="item.title" class="banner-img">
        <div class="banner-overlay" v-if="item.title">
        	<p class="banner-title">{{ item.title }}</p>
        	<p class="banner-desc" v-if="item.desc">{{ item.desc }}</p>
        </div>
      </mt-swipe-item>
    </mt-swipe>
</div>
</template>
<script>
    export default {
        data () {
            return {
              banner: [
              	{
              		src: './static/banner1.jpg',
              		title: '限时特惠',
              		desc: '精选好物低至5折'
              	},
              	{
              		src: './static/banner2.jpg',
              		title: '新人专享',
              		desc: '首次下单立减20元'
              	},
              	{
              		src: './static/banner3.jpg',
              		title: '品牌特卖',
              		desc: '大牌正品放心购'
              	},
              	{
              		src: './static/banner4.jpg',
              		title: '每日秒杀',
              		desc: '超值好物每日更新'
              	}
              ]
            }
        }
    }
</script>
<style scoped>
.banner{
    width: 100%;
    height: 18rem;
    position: relative;
    overflow: hidden;
    margin: 0.8rem 0;
    box-sizing: border-box;
}
.mint-swipe {
	height: 18rem;
}
.banner-img{
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 0;
}
.banner-overlay {
	position: absolute;
	bottom: 0;
	left: 0;
	right: 0;
	padding: 2rem 1.5rem;
	background: linear-gradient(transparent, rgba(0,0,0,0.7));
	color: #fff;
}
.banner-title {
	font-size: 1.8rem;
	font-weight: 700;
	margin-bottom: 0.5rem;
}
.banner-desc {
	font-size: 1.3rem;
	opacity: 0.95;
}
.mint-swipe-indicator {
	width: 0.6rem;
	height: 0.6rem;
	background-color: rgba(255,255,255,0.4);
	opacity: 1;
	transition: all 0.3s ease;
}
.mint-swipe-indicator.is-active {
	background-color: #ffda44;
	transform: scale(1.2);
}
</style>
