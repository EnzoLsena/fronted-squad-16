<script setup lang="ts">
import { ref, onMounted } from 'vue';
import api from '@/services/api';
import { PhPencilSimple, PhTrash } from "@phosphor-icons/vue";

// Tipos
interface Combo {
  comboId: number;
  descricao: string;
  valorCombo: number;
  validadeInicio: string; 
  validadeFim: string;
  setorId: number; 
}

// Variáveis de Estado (Tabela)
const combos = ref<Combo[]>([]);
const isLoading = ref(true);
const errorMessage = ref('');

// Variáveis de Estado (Modal de Criação)
const dialogCreate = ref(false); 
const isCreating = ref(false); 
const createError = ref(''); 
const newCombo = ref({
  descricao: '',
  setorId: null, 
  valorCombo: 0,
  validadeInicio: null,
  validadeFim: null,
  itens: [] 
});

// Definição da Tabela
const headers = [
  { title: 'Descrição do combo', key: 'descricao' },
  { title: 'Data de início', key: 'validadeInicio' },
  { title: 'Valor', key: 'valorCombo' },
  { title: 'Setor', key: 'setorId' }, 
  { title: 'Data de fim', key: 'validadeFim' },
  { title: 'Ações', key: 'actions', sortable: false, align: 'end' as const },
];

// Função de busca
const fetchCombos = async () => {
  isLoading.value = true;
  errorMessage.value = '';
  try {
    const response = await api.get('/api/v1/combos');
    combos.value = response.data;
  } catch (error: any) {
    console.error("Erro ao buscar combos:", error);
    if (error.response && error.response.status === 401) {
      errorMessage.value = "Você não tem permissão para ver esta página.";
    } else {
      errorMessage.value = "Não foi possível carregar os combos.";
    }
  } finally {
    isLoading.value = false;
  }
};

// Funções de Ação (Tabela)
const handleEdit = (item: Combo) => {
  console.log("EDITAR:", item.comboId);
  alert(`Editar combo: ${item.descricao}. (Em breve)`);
};

const handleDelete = async (item: Combo) => {
  console.log("DELETAR:", item.comboId);
  if (confirm(`Tem certeza que deseja deletar o combo "${item.descricao}"?`)) {
    try {
      await api.delete(`/api/v1/combos/${item.comboId}`);
      combos.value = combos.value.filter(
        c => c.comboId !== item.comboId
      );
    } catch (error: any) {
      console.error("Erro ao deletar combo:", error);
      if (error.response && error.response.data?.error) {
        errorMessage.value = error.response.data.error;
      } else {
        errorMessage.value = "Não foi possível deletar o combo.";
      }
    } 
  }
};


// Funções de Ação (Modal)
const openCreateDialog = () => {
  newCombo.value = {
    descricao: '',
    setorId: null,
    valorCombo: 0,
    validadeInicio: null,
    validadeFim: null,
    itens: []
  };
  createError.value = ''; 
  isCreating.value = false; 
  dialogCreate.value = true; 
};

const handleCreateCombo = async () => {
  isCreating.value = true; 
  createError.value = '';  

  try {
    await api.post('/api/v1/combos', newCombo.value);
    dialogCreate.value = false; 
    fetchCombos(); 
    
  } catch (error: any) {
    console.error("Erro ao criar combo:", error);
    if (error.response && error.response.data?.error) {
      createError.value = error.response.data.error;
    } else {
      createError.value = "Erro ao salvar combo. Verifique os dados e tente novamente.";
    }
  } finally {
    isCreating.value = false; 
  }
};


// Funções de Formatação
const formatarSetor = (setorId: number) => {
  switch (setorId) {
    case 1: return 'SEED Central';
    case 2: return 'Dep. Compras';
    case 3: return 'DR Norte';
    case 4: return 'IE João Paulo II';
    case 5: return 'IE Maria das Dores';
    default: return 'Desconhecido';
  }
};
const formatarData = (dataISO: string) => {
  if (!dataISO) return 'N/A';
  const data = new Date(dataISO);
  return data.toLocaleDateString('pt-BR', { timeZone: 'UTC' });
};
const formatarValor = (valor: number) => {
  return valor.toLocaleString('pt-BR', {
    style: 'currency',
    currency: 'BRL',
  });
};

onMounted(() => {
  fetchCombos();
});
</script>

<template>
  <div class="combos-page">
    <h1 class="text-h4 mb-4">Combos</h1>
    
    <VCard>
      <VCardTitle>
        Lista de Combos
        <VSpacer />
        <VBtn color="primary" @click="openCreateDialog">
          + Novo combo
        </VBtn>
      </VCardTitle>
      
      <VCardText>
        <div v-if="isLoading" class="text-center">
          <VProgressCircular indeterminate color="primary" />
          <p>Carregando combos...</p>
        </div>

        <VAlert v-if="errorMessage && !isLoading" type="error" variant="tonal" class="mb-4">
          {{ errorMessage }}
        </VAlert>
        
        <VDataTable
          v-if="!isLoading"
          :headers="headers"
          :items="combos"
          item-value="comboId"
          class="elevation-1"
          no-data-text="Nenhum combo encontrado."
        >
          <template #item.validadeInicio="{ item }">
            <span>{{ formatarData(item.validadeInicio) }}</span>
          </template>
          <template #item.validadeFim="{ item }">
            <span>{{ formatarData(item.validadeFim) }}</span>
          </template>
          <template #item.valorCombo="{ item }">
            <span>{{ formatarValor(item.valorCombo) }}</span>
          </template>
          <template #item.setorId="{ item }">
            <span>{{ formatarSetor(item.setorId) }}</span>
          </template>
          
          <template #item.actions="{ item }">
            <VBtn icon color="blue" variant="text" size="small" @click="handleEdit(item)" title="Editar">
              <PhPencilSimple :size="20" />
            </VBtn>
            <VBtn icon color="red" variant="text" size="small" @click="handleDelete(item)" title="Deletar">
              <PhTrash :size="20" />
            </VBtn>
          </template>
        </VDataTable>
        
      </VCardText>
    </VCard>
    
    <VDialog v-model="dialogCreate" max-width="600px" persistent>
      <VCard :loading="isCreating">
        <VCardTitle class="text-h5">
          Criar combo
        </VCardTitle>
        
        <VCardText>
          <VAlert
            v-if="createError"
            type="error"
            variant="tonal"
            class="mb-4"
          >
            {{ createError }}
          </VAlert>

          <VRow>
            <VCol cols="12">
              <VTextField
                v-model="newCombo.descricao"
                label="Qual a descrição do combo?"
                variant="outlined"
                :disabled="isCreating"
              />
            </VCol>
            
            <VCol cols="12">
              <VTextField
                v-model.number="newCombo.setorId"
                label="Qual o setor do combo?"
                variant="outlined"
                type="number"
                hint="Provisório: digite o ID do setor. Ex: 1 para SEED Central"
                :disabled="isCreating"
              />
            </VCol>
            
            <VCol cols="12" sm="6">
              <VTextField
                v-model="newCombo.validadeInicio"
                label="Data de início"
                variant="outlined"
                type="date"
                :disabled="isCreating"
              />
            </VCol>
            <VCol cols="12" sm="6">
              <VTextField
                v-model="newCombo.validadeFim"
                label="Data de fim"
                variant="outlined"
                type="date"
                :disabled="isCreating"
              />
            </VCol>

            <VCol cols="12">
              <VTextField
                v-model.number="newCombo.valorCombo"
                label="Qual o valor do combo?"
                variant="outlined"
                type="number"
                prefix="R$"
                :disabled="isCreating"
              />
            </VCol>
          </VRow>
          
          <p class="text-caption mt-4">
            Em breve: Adicionar itens ao combo.
          </p>
          
        </VCardText>
        
        <VCardActions>
          <VSpacer />
          <VBtn color="grey" @click="dialogCreate = false" :disabled="isCreating">
            Cancelar
          </VBtn>
          <VBtn color="primary" @click="handleCreateCombo" :loading="isCreating">
            + Adicionar
          </VBtn>
        </VCardActions>
      </VCard>
    </VDialog>
    
  </div>
</template>