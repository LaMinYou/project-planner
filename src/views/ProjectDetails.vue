<template>
  <form class="container" @submit.prevent="submitProject">
    <div>
        <input type="text" placeholder="Project Title" v-model="project.title">
        <textarea placeholder="Project Content" v-model="project.content"></textarea>
        <button>Submit</button>
    </div>
  </form>
</template>

<script>
export default {
    props: ['id'],
    data(){
        return{
            project:{
                title:"",
                content:"",
                complete: false
            },
            api: "http://localhost:3000/projects/",
        }
    },
    methods:{
        async getProjectDetails(id){
            try {
                let res = await fetch(this.api + id)
                if(res.status == 404){
                    throw new Error("Something went wrong!");
                 }
                let data = await res.json();
                this.project = data;
            } catch (error) {
                console.log(error);
            }
        },
        submitProject(){
            if(this.id == "new"){
                this.createProject();
            }else{
                this.updateProject();
            }
        },
        async createProject(){
            try {
                let res = await fetch(this.api,{
                    method: "POST",
                    headers: {
                        "Content-Type": "application/json"
                    },
                    body: JSON.stringify(this.project)
                })
                this.$router.push("/");
            } catch (error) {
                console.log(error);
            }
        },
        async updateProject(){
            try {
                let res = await fetch(this.api + this.id,{
                    method: "PATCH",
                    headers: {
                        "Content-Type": "application/json"
                    },
                    body: JSON.stringify(this.project)
                })
                this.$router.push("/");
            } catch (error) {
                console.log(error);
            }
        },
    },
    mounted(){
        if(this.id == "new"){
            //
        }else{
            this.getProjectDetails(this.id)
        }
    }
}
</script>

<style>
    .container{
        max-width: 500px;
        box-shadow: 5px 5px 3px rgba(0,0,0,0.5);
        border-radius: 5px;
        display: flex;
        justify-content: center;
        align-items: center;
        flex-direction: column;
        background: #fff;
        padding: 15px;
        margin: 30px auto;
    }
    .container input, .container textarea{
        width: 100%;
        margin: 10px 0;
        outline: none;
        padding: 5px;
        border: none;
        border-bottom: 2px solid #42b983;
    }
    .container button{
        display: inline-block;
        padding: 10px 20px;
        border: none;
        outline: none;
        background: #42b983;
        color: #fff;
        cursor: pointer;
        border-radius: 5px;
        font-size: 1em;
        margin-top: 15px;
    }
</style>