<script setup lang="ts">
import { ref, onMounted, computed } from 'vue';
import api from '@/services/api';
import { PhPencilSimple, PhTrash, PhPlus, PhX } from "@phosphor-icons/vue";

interface Combo {
  comboId: number;
  descricao: string;
  setorId: number;
  competenciaId: number | null; 
}

interface ComboItem {
  itemId: number;
  quantidade: number;
}

interface Setor {
  setorId: number;
  nome: string;
}

interface Competencia {
  compId: number;
  ano: number;
  mes: number;
}

interface Item {
  itemId: number;
  nome: string;
  descricao: string;
}

const combos = ref<Combo[]>([]);
const isLoading = ref(true);
const errorMessage = ref('');

const allSetores = ref<Setor[]>([]);
const allCompetencias = ref<Competencia[]>([]);
const allItens = ref<Item[]>([]); 
const isLoadingCatalogs = ref(true); 

const dialogCreate = ref(false); 
const isCreating = ref(false); 
const createError = ref(''); 

const newCombo = ref({
  descricao: '',
  setorId: null as number | null, 
  competenciaId: null as number | null,
  itens: [] as ComboItem[]
});

const newItem = ref({
  itemId: null as number | null, 
  quantidade: 1
});

const headers = [
  { title: 'Descrição do combo', key: 'descricao' },
  { title: 'Setor', key: 'setorId' }, 
  { title: 'Competência', key: 'competenciaId' }, 
  { title: 'Ações', key: 'actions', sortable: false, align: 'end' as const },
];

const mesesDoAno = [
  'Janeiro', 'Fevereiro', 'Março', 'Abril', 'Maio', 'Junho',
  'Julho', 'Agosto', 'Setembro', 'Outubro', 'Novembro', 'Dezembro'
];

const formatarNomeCompetencia = (comp: Competencia) => {
  if (!comp) return 'N/A';
  const nomeMes = mesesDoAno[comp.mes - 1] || 'Mês Inválido';
  return `${nomeMes}, ${comp.ano}`;
};

const getSetorNome = (id: number) => {
  const setor = allSetores.value.find(s => s.setorId === id);
  return setor ? setor.nome : `Setor ID: ${id}`;
};

const getCompetenciaNome = (id: number | null) => {
  if (id === null) return 'N/A'; 
  const comp = allCompetencias.value.find(c => c.compId === id);
  return comp ? formatarNomeCompetencia(comp) : `Comp. ID: ${id}`;
};

const getItemNome = (id: number | null) => {
  if (id === null) return 'N/A';
  const item = allItens.value.find(i => i.itemId === id);
  return item ? item.nome : `Item ID: ${id}`;
};


// Funções de API

const fetchCombos = async () => {
  isLoading.value = true;
  errorMessage.value = '';
  try {
    const response = await api.get('/api/v1/combos');
    combos.value = response.data;
  } catch (error: any) {
    console.error("Erro ao buscar combos:", error);
    errorMessage.value = "Não foi possível carregar os combos.";
  } finally {
    isLoading.value = false;
  }
};

const fetchCatalogs = async () => {
  isLoadingCatalogs.value = true;
  try {
    const [setoresRes, compRes, itensRes] = await Promise.all([
      api.get<Setor[]>('/api/v1/setores'),
      api.get<Competencia[]>('/api/v1/competencias'),
      api.get<Item[]>('/api/v1/itens') 
    ]);
    
    allSetores.value = setoresRes.data;
    allCompetencias.value = compRes.data.sort((a, b) => b.ano - a.ano || b.mes - a.mes);
    allItens.value = itensRes.data; 

  } catch (error) {
    console.error("Erro ao buscar catálogos:", error);
    errorMessage.value = "Erro ao carregar dados de Setores, Competências ou Itens.";
  } finally {
    isLoadingCatalogs.value = false;
  }
};

const competenciaOptions = computed(() => {
  return allCompetencias.value.map(comp => ({
    value: comp.compId,
    title: formatarNomeCompetencia(comp) 
  }));
});

const setorOptions = computed(() => {
  return allSetores.value.map(setor => ({
    value: setor.setorId,
    title: setor.nome 
  }));
});

const itemOptions = computed(() => {
  return allItens.value.map(item => ({
    value: item.itemId,
    title: item.nome
  }));
});

const handleEdit = (item: Combo) => {
  alert(`Editar combo: ${item.descricao}. (Ainda em desenvolvimento)`);
};

const handleDelete = async (item: Combo) => {
  errorMessage.value = ''; 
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

const openCreateDialog = () => {
  newCombo.value = {
    descricao: '',
    setorId: null,
    competenciaId: null,
    itens: []
  };
  newItem.value = { itemId: null, quantidade: 1 };
  createError.value = ''; 
  dialogCreate.value = true; 
  isCreating.value = false; 
};

const handleAddItemToCombo = () => {
  if (!newItem.value.itemId || !newItem.value.quantidade) {
    createError.value = "Selecione um Item e a Quantidade.";
    return;
  }
  newCombo.value.itens.push({
    itemId: newItem.value.itemId,
    quantidade: newItem.value.quantidade
  });
  newItem.value = { itemId: null, quantidade: 1 };
  createError.value = '';
};

const handleRemoveItemFromCombo = (index: number) => {
  newCombo.value.itens.splice(index, 1);
};

const handleCreateCombo = async () => {
  isCreating.value = true; 
  createError.value = ''; 

  if (!newCombo.value.competenciaId || !newCombo.value.setorId) {
    createError.value = "Setor e Competência são obrigatórios.";
    isCreating.value = false;
    return;
  }
  if (newCombo.value.itens.length === 0) {
     createError.value = "Você deve adicionar pelo menos um item ao combo.";
     isCreating.value = false;
     return;
  }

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


onMounted(() => {
  fetchCombos();
  fetchCatalogs(); 
});
</script>

<template>
  <div class="combos-page pa-4">
    <VRow class="mb-4 align-center">
      <VCol cols="12" md="6">
        <h1 class="text-h4">Gerenciar Combos</h1>
      </VCol>
      <VCol cols="12" md="6" class="d-flex justify-end">
        <VBtn color="primary" @click="openCreateDialog" prepend-icon="mdi-plus-box">
          + Novo combo
        </VBtn>
      </VCol>
    </VRow>
    
    <VCard class="rounded-lg">
      <VCardTitle>
        Lista de Combos
      </VCardTitle>
      
      <VCardText>
        <div v-if="isLoading || isLoadingCatalogs" class="text-center py-8">
          <VProgressCircular indeterminate color="primary" />
          <p class="mt-4">Carregando dados...</p>
        </div>

        <VAlert v-if="errorMessage && !isLoading" type="error" variant="tonal" class="mb-4" closable>
          {{ errorMessage }}
        </VAlert>
        
        <VDataTable
          v-if="!isLoading && !isLoadingCatalogs"
          :headers="headers"
          :items="combos"
          item-value="comboId"
          class="elevation-1"
          no-data-text="Nenhum combo encontrado."
        >
          <template #item.setorId="{ item }">
            <span>{{ getSetorNome(item.setorId) }}</span>
          </template>
          
          <template #item.competenciaId="{ item }">
            <span>{{ getCompetenciaNome(item.competenciaId) }}</span>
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
    
    <VDialog v-model="dialogCreate" max-width="700px" persistent>
      <VCard :loading="isCreating || isLoadingCatalogs">
        <VCardTitle class="text-h5">
          Criar novo Combo
        </VCardTitle>
        
        <VCardText>
          <VAlert
            v-if="createError"
            type="error"
            variant="tonal"
            class="mb-4"
            closable
          >
            {{ createError }}
          </VAlert>

          <VRow>
            <VCol cols="12">
              <VTextField
                v-model="newCombo.descricao"
                label="Qual a descrição do combo? (Ex: Combo Básico Escolar)"
                variant="outlined"
                :disabled="isCreating"
              />
            </VCol>
            
            <VCol cols="12" sm="6">
              <VSelect
                v-model="newCombo.setorId"
                :items="setorOptions"
                label="Selecione o Setor"
                variant="outlined"
                :loading="isLoadingCatalogs"
                :disabled="isCreating"
              />
            </VCol>
            
            <VCol cols="12" sm="6">
              <VSelect
                v-model="newCombo.competenciaId"
                :items="competenciaOptions"
                label="Selecione a Competência"
                variant="outlined"
                :loading="isLoadingCatalogs"
                :disabled="isCreating"
              />
            </VCol>

            <VCol cols="12">
              <VDivider class="my-4" />
              <h3 class="text-h6 mb-2">Itens do Combo</h3>
            </VCol>

            <VCol cols="12" v-if="newCombo.itens.length > 0">
              <VList lines="one" density="compact" class="rounded-lg border">
                <VListItem
                  v-for="(item, index) in newCombo.itens"
                  :key="index"
                  :title="getItemNome(item.itemId)"
                  :subtitle="`Quantidade: ${item.quantidade}`"
                >
                  <template v-slot:append>
                    <VBtn 
                      icon 
                      color="red" 
                      variant="text" 
                      size="small" 
                      @click="handleRemoveItemFromCombo(index)"
                    >
                      <PhX :size="16" />
                    </VBtn>
                  </template>
                </VListItem>
              </VList>
            </VCol>
            <VCol cols="12" v-else>
               <p class="text-caption text-center">Nenhum item adicionado.</p>
            </VCol>

            <VCol cols="12" sm="6">
               <VSelect
                v-model="newItem.itemId"
                :items="itemOptions"
                label="Selecione um Item"
                variant="outlined"
                :loading="isLoadingCatalogs"
                :disabled="isCreating"
              />
            </VCol>
            <VCol cols="12" sm="4">
               <VTextField
                v-model.number="newItem.quantidade"
                label="Quantidade"
                variant="outlined"
                type="number"
                :min="1"
                :disabled="isCreating"
              />
            </VCol>
            <VCol cols="12" sm="2" class="d-flex align-center">
              <VBtn 
                color="blue" 
                @click="handleAddItemToCombo" 
                :disabled="isCreating"
                icon
                title="Adicionar Item"
              >
                <PhPlus :size="20" />
              </VBtn>
            </VCol>

          </VRow>
          
        </VCardText>
        
        <VCardActions>
          <VSpacer />
          <VBtn color="grey" @click="dialogCreate = false" :disabled="isCreating">
            Cancelar
          </VBtn>
          <VBtn color="primary" @click="handleCreateCombo" :loading="isCreating">
            + Salvar Combo
          </VBtn>
        </VCardActions>
      </VCard>
    </VDialog>
    
  </div>
</template>