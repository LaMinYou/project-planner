<template>
    <div>
        <FilterNavbar @current="current=$event" :current="current"  />
    </div>
  <div v-for="project in filteredProjects" :key="project.id">
        <SingleProject :project="project" @complete="completeProject" @delete="deleteProject" />
  </div>
</template>

<script>
import FilterNavbar from '../components/FilterNavbar'
import SingleProject from '../components/SingleProject'
export default {
  components: {
    FilterNavbar, SingleProject },
    data(){
        return{
            projects: [],
            current: "all",
        }
    },
    methods: {
        getProjects(){
            fetch("http://localhost:3000/projects/")
            .then(res =>{
                return res.json();
            })
            .then(datas =>{
                this.projects = datas;
            })
            .catch(err =>{
                console.log(err.message);
            })
        },
        completeProject(id){
            let findProject = this.projects.find(project =>{
                return project.id === id
            })
            findProject.complete = !findProject.complete;
        },
        deleteProject(id){
            this.projects = this.projects.filter(project =>{
                return project.id !== id;
            })
        }
    },
    mounted(){
        this.getProjects()
    },
    computed: {
        filteredProjects(){
            if(this.current == "completed"){
                return this.projects.filter(project => project.complete)
            }else if(this.current == "ongoing"){
                return this.projects.filter(project => !project.complete);
            }
            return this.projects;
        }
    }
}
</script>

<style>

</style>