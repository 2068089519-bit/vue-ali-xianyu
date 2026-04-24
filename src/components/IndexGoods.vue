<template>
	<div class="goodsbox">
        <ul class="goodslist">
	        <li v-for="data in goodslist" @click="util.toast" key="data.id">
	          <div class="item">
	            <p class="typelist-title">{{data.title}}</p>
	            <p class="typelist-desc">{{data.desc}}</p>
	            <img :src="data.src" class="typelist-img">
	          </div>
	    	</li>    
        </ul>
	</div>
</template>
<script>
	export default {
		props: {
       	 goodslist: {
       	 	type: Array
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
}
.goodsbox{
	padding: 1rem 0.5rem;
    background-color: #fff;
    box-shadow: 0 2px 8px rgba(0,0,0,0.05);
}
.goodslist{
    width: 100%;
    height: auto;
    overflow: hidden;
    display: flex;
    text-align: center;
    justify-content: space-around;
}
.goodslist li{
    position: relative;
    width: 23%;
    padding: 0.8rem 0.5rem;
    border-radius: 0.8rem;
    background-color: #fafafa;
    transition: all 0.3s ease;
}
.goodslist li:active {
    background-color: #f0f0f0;
    transform: scale(0.98);
}

.typelist-img{
    width: 3.5rem;
    height: 3.5rem;
    margin-bottom: 0.5rem;
}
.typelist-title{
    font-size: 1.25rem;
    color: #333;
    font-weight: 600;
}
.typelist-desc{
    color: #999;
    font-size: 0.95rem;
    margin-top: 0.2rem;
}
</style>