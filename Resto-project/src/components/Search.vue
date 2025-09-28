<template>
<div class="result">
    <div v-if="result.length">
    <h2>Search Reasult:</h2>

    <ul>
        <l1 v-for="item in result":key=item.id>
            {{ item.name }}
            {{ item.address }}
        </l1>
       
    </ul>
    
    </div>
    <p v-else-if="search">No Resturent Found</p>
</div>

</template>


<script>
export default {
    name:"SearchResult",
    props:{
        search:String,
        result:Array
    }
}

</script>