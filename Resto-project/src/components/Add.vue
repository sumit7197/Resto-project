<script>
import Header from './Header.vue';
import axios from 'axios';
export default{
    name:"Add",
    components:{Header},
     data(){
        return{
            resturent:{
            name:"",
            address:"",
            contact:""
            }
        }
     },
        mounted() {
        let user=localStorage.getItem('user-info');
        if(!user){
            this.$router.push({name:"signup"})
        }
    },
    methods: {
     async   addResturnt(){
            console.log(this.resturent);
            const result= await axios.post("http://localhost:3000/resturent",{
                name:this.resturent.name,
                Address:this.resturent.address,
                contact:this.resturent.contact,
            });
            if(result.status=201){
                this.$router.push({name:"Home"})
            }
            console.log(result);
            
        }
    },
}
</script>


<template>
    <Header/>

   <h1>Hello usser , welcome on Add to restorent page</h1>    
   <form class="add">
    <input type="text" name="name" placeholder="Enter name" v-model="resturent.name"/>
        <input type="text" name="address" placeholder="Enter Address" v-model="resturent.address"/>
            <input type="text" name="contact" placeholder="Enter contact" v-model="resturent.contact"/>
            <button type="button" @click="addResturnt()">Add new resturent</button>
   </form> 
    
</template>


<style scoped>
.add input {
    width: 300px;
    height: 40px;
    padding-left: 20px;
    display: block;
    margin-bottom: 30px;
    margin-right: auto;
    margin-left: auto;
    border: 1px solid skyblue;
}

.add button {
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