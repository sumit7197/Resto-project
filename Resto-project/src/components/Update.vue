<script>

import Header from './Header.vue'
import axios from 'axios';

export default{
    name:"Update",
    components:{Header},
         data(){
        return{
            resturent:{
            name:"",
            Address:"",
            contact:""
            }
        }
     },
       async mounted() {
        let user=localStorage.getItem('user-info');
        if(!user){
            this.$router.push({name:"signup"})
        }
        const result= await axios.get('http://localhost:3000/resturent/'+this.$route.params.id);
                console.warn(result.data);
                this.resturent=result.data    
    },
    methods: {
        async updaterest(){
            console.log(this.resturent);
            
              const result= await axios.put("http://localhost:3000/resturent/"+this.$route.params.id,{
                name:this.resturent.name,
                Address:this.resturent.Address,
                contact:this.resturent.contact,
            });
            if(result.status=200){
                this.$router.push({name:"Home"})
            }
        }
    },

}
</script>


<template>
    <Header/>

   <h1>Hello usser , welcome on update restorent page</h1> 
   <form class="update">
    <input type="text" name="name" placeholder="Enter name" v-model="resturent.name"/>
        <input type="text" name="address" placeholder="Enter Address" v-model="resturent.Address"/>
            <input type="text" name="contact" placeholder="Enter contact" v-model="resturent.contact"/>
            <button type="button" @click="updaterest()">Update Resturent</button>
   </form>     
    
</template>


<style scoped>
.update input {
    width: 300px;
    height: 40px;
    padding-left: 20px;
    display: block;
    margin-bottom: 30px;
    margin-right: auto;
    margin-left: auto;
    border: 1px solid skyblue;
}

.update button {
    width: 320px;
    height: 40px;
    padding-left: 20px;
    display: block;
    margin-bottom: 30px;
    margin-right: auto;
    margin-left: auto;
    border: 1px solid skyblue;
    background-color: skyblue;
    color: white;

}
h1{
    text-align: center;
}
</style>