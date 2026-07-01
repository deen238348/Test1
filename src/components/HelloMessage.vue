<script setup>
    defineProps({
        nama:{
            type: String,
            default: 'TVETMARA'
            }
    })
</script>


<template>
    <div class="container" > 
        <h1>HELLO WORLD</h1>  
        <br>
        <p>{{ nama }}</p>   
    </div>
</template>


<style scoped>
    .container {
        border: 2px dotted black;
        padding: 40px;
        background-color: violet;
        box-shadow: 10px 10px;
        border-radius: 10px;
        text-align: center;
        margin: 10px;
        }
</style>