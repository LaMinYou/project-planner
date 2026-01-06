<template>
  <div :class="{complete:project.complete}" class="card">
    <div class="card-header">
        <h3 @click="showContent=!showContent">{{ project.title }}</h3>
        <div class="icons">
           <i class="fa-solid fa-trash" @click="deleteProject"></i>
           <router-link :to="{name: 'ProjectDetails', params: {id: project.id}}">
                <i class="fa-solid fa-pencil"></i>
           </router-link>
           <i :class="{done:project.complete}" class="fa-solid fa-check" @click="completeProject"></i>
        </div>
    </div>
    <div v-if="showContent" class="content">
        <p>
            {{ project.complete }}
        </p>
    </div>
  </div>
</template>

<script>
export default {
    props: ['project'],
    data(){
        return{
            showContent: false,
            api: "http://localhost:3000/projects/",
        }
    },
    methods:{
        completeProject(){
            fetch(this.api + this.project.id,{
                method:"PATCH",
                headers:{
                    "Content-Type":"application/json"
                },
                body:JSON.stringify({
                    complete:!this.project.complete
                })
            })
            .then(()=>{
                //this.$emit("complete", this.project.id)
                this.project.complete = !this.project.complete
            })
            .catch(err =>{
                console.log(err);
            })
        },
        async deleteProject(){
            try{
                let res = await fetch(this.api + this.project.id,{method: "DELETE"});
                console.log(res);
                if(res.status == 404){
                    throw new Error("Something went wrong!")
                }
                this.$emit("delete", this.project.id);
            }catch(err){
                console.log(err);
            }
        }
    }
}
</script>

<style>
    .card{
        max-width: 500px;
        padding: 7px 20px;
        border-radius: 5px;
        margin: 15px auto;
        background: #fff;
        border-left: 5px solid red;
        text-align: left;
    }
    .card a{
        color: #2c3e50;
    }
    .complete{
        border-left: 5px solid green;
    }
    .card .card-header{
        display: flex;
        justify-content: space-between;
        align-items: center;
    }
    .card-header h3{
        cursor: pointer;
    }
    .card-header .icons i{
        margin: 0 7px;
        cursor: pointer;
    }
    .card-header .icons i:hover{
        color: #aaa8a8;
    }
    .done{
        color: rgb(29, 228, 29);
        font-weight: bold;
    }
</style>