<script setup lang="ts">
import { ref } from 'vue';
import type Tarefa from './model/Tarefa';
const texto = ref("")

const proximoId = ref(2)

function adicionarTarefa(){
  const novaTarefa: Tarefa = {
    id: proximoId.value++,
    descricao: tarefa.value.descricao,
    status: tarefa.value.status || false
  }
  tarefas.value.push(novaTarefa)
  tarefa.value = { id: 0, descricao: '', status: false }
}

function alternarStatus(tarefa: Tarefa){
  tarefa.status = !tarefa.status
}

const tarefas = ref([
  {
    id: 1,
    descricao: "tarefa",
    status: true
  }
]) 

const tarefa = ref<Tarefa>({
  id: 0,
  descricao: '',
  status: false
})

</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col">
          <h1>You did it!</h1>
          <form @submit.prevent="adicionarTarefa">
            <div class="mb-3">
              <label for="descricao" class="form-label">Descrição</label>
              <input v-model="tarefa.descricao" type="text" class="form-control" id="descricao" required>
            </div>
            <div class="mb-3">
              <label for="s tatus" class="form-label">Status</label>
              <input v-model="tarefa.status" type="checkbox" id="status">
            </div>
            <button type="submit" class="btn btn-primary">Adicionar Tarefa</button>
          </form>
      </div>
    </div>
  </div>
</template>

<style scoped></style>
