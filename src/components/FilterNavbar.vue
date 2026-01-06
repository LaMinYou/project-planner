<template>
  <div class="filternav">
    <span :class="{active:current==='all'}" @click="handleFilter('all')">View All</span>
    <span :class="{active:current==='completed'}" @click="handleFilter('completed')">Completed</span>
    <span :class="{active:current==='ongoing'}" @click="handleFilter('ongoing')">Ongoing</span>
  </div>
</template>

<script>
export default {
    props: ['current'],
    methods:{
        handleFilter(filter){
            
            this.$emit("current", filter);
        }
    }
}
</script>

<style scoped>
    .filternav{
        text-transform: uppercase;
        text-align: left;
        margin: 0 auto;
        max-width: 500px;
    }
    .filternav span{
        padding-right: 10px;
        cursor: pointer;
        color: #717171;
        font-weight: bold;
        font-size: 0.8em;
    }
    span.active{
        color: #000;
    }
</style>