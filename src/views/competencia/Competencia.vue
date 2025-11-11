<script setup lang="ts">
import { ref, onMounted, computed } from 'vue';
import api from '@/services/api';

// Tipos
interface Competencia {
  compId: number;
  ano: number;
  mes: number;
  dataAbertura: string | null;
  dataFechamento: string | null;
  abertaPor: number; // ID do usuário
  fechadaPor: number | null; // ID do usuário
}

// Variáveis de Estado
const competencias = ref<Competencia[]>([]);
const isLoading = ref(true);
const errorMessage = ref('');
const successMessage = ref('');

// Variáveis para dados do Admin (lidos do localStorage)
const adminUserId = ref<number | null>(null);
const adminUserName = ref<string>('Admin');

// Estado do Modal de Criar
const dialogCreate = ref(false);
const isSubmittingCreate = ref(false);
const createError = ref('');

// Estado do Modal de Fechar
const dialogCloseConfirmVisible = ref(false); // O boolean que o VDialog espera
const itemToClose = ref<Competencia | null>(null); // O item que vamos fechar
const isSubmittingClose = ref(false);

// Formulário de Nova Competência
const newCompetenciaForm = ref({
  ano: new Date().getFullYear(),
  mes: new Date().getMonth() + 1, 
});

// Definição da Tabela
const headers = [
  { title: 'Status', key: 'status' },
  { title: 'Competência', key: 'nome' },
  { title: 'Data Abertura', key: 'dataAbertura' },
  { title: 'Data Fechamento', key: 'dataFechamento' },
  { title: 'Ações', key: 'actions', sortable: false },
];

const mesesDoAno = [
  'Janeiro', 'Fevereiro', 'Março', 'Abril', 'Maio', 'Junho',
  'Julho', 'Agosto', 'Setembro', 'Outubro', 'Novembro', 'Dezembro'
];

// Funções de API

const fetchCompetencias = async () => {
  isLoading.value = true;
  errorMessage.value = '';
  try {
    const response = await api.get<Competencia[]>('/api/v1/competencias');
    competencias.value = response.data.sort((a, b) => b.ano - a.ano || b.mes - a.mes);
  } catch (error: any) {
    console.error("Erro ao buscar competências:", error);
    errorMessage.value = "Não foi possível carregar as competências.";
  } finally {
    isLoading.value = false;
  }
};

const handleAbrirCompetencia = async () => {
  // Usa o ID do admin pego do localStorage
  if (!adminUserId.value) {
    createError.value = "Usuário admin não encontrado. Faça login novamente.";
    return;
  }
  
  isSubmittingCreate.value = true;
  createError.value = '';
  successMessage.value = '';

  const dto = {
    ano: newCompetenciaForm.value.ano,
    mes: newCompetenciaForm.value.mes,
    abertaPor: adminUserId.value, // ID do admin logado
    dataAbertura: null 
  };

  try {
    await api.post('/api/v1/competencias', dto);
    successMessage.value = `Competência ${formatarNome(newCompetenciaForm.value)} aberta com sucesso!`;
    dialogCreate.value = false; 
    await fetchCompetencias(); 
  } catch (error: any) {
    console.error("Erro ao abrir competência:", error);
    if (error.response && error.response.data.error) {
      createError.value = error.response.data.error; 
    } else {
      createError.value = "Ocorreu um erro ao tentar abrir a competência.";
    }
  } finally {
    isSubmittingCreate.value = false;
  }
};

// Lógica de Fechamento
const handleFecharCompetencia = async () => {
  if (!itemToClose.value || !adminUserId.value) {
    errorMessage.value = "Erro interno: ID do usuário ou da competência não encontrado.";
    return;
  }

  isSubmittingClose.value = true;
  errorMessage.value = '';
  successMessage.value = '';

  const compId = itemToClose.value.compId;
  const dto = {
    fechadaPor: adminUserId.value, // ID do admin logado
    dataFechamento: null
  };

  try {
    await api.post(`/api/v1/competencias/${compId}/fechar`, dto);
    successMessage.value = `Competência ${formatarNome(itemToClose.value)} fechada com sucesso.`;
    await fetchCompetencias(); // Recarrega a tabela
  } catch (error: any) {
    console.error("Erro ao fechar competência:", error);
    if (error.response && error.response.data.error) {
      errorMessage.value = error.response.data.error;
    } else {
      errorMessage.value = "Ocorreu um erro ao tentar fechar a competência.";
    }
  } finally {
    isSubmittingClose.value = false;
    dialogCloseConfirmVisible.value = false; // Fecha o modal
    itemToClose.value = null; // Limpa o item
  }
};

// Funções de Formatação (Helpers)

const formatarNome = (comp: { ano: number, mes: number }) => {
  if (!comp) return 'N/A';
  const nomeMes = mesesDoAno[comp.mes - 1] || 'Mês Inválido';
  return `${nomeMes}, ${comp.ano}`;
};

const formatarData = (dataISO: string | null) => {
  if (!dataISO) return '—';
  const data = new Date(dataISO);
  return data.toLocaleDateString('pt-BR', { timeZone: 'UTC' }); 
};

const getStatus = (comp: Competencia) => {
  return comp.dataFechamento ? 'Fechada' : 'Aberta';
};

// Função para abrir o modal de confirmação
const openCloseConfirm = (item: Competencia) => {
  itemToClose.value = item;
  dialogCloseConfirmVisible.value = true;
};

// Ler o Admin do localStorage (igual ao App.vue)
const loadAdminData = () => {
  const sessionData = localStorage.getItem('user_session');
  if (sessionData) {
    try {
      const userData = JSON.parse(sessionData);
      adminUserId.value = userData.userId; // Esperamos que o ID esteja no crachá
      adminUserName.value = userData.name || 'Admin';
      
      // Se o userId não estiver no crachá, mas o token estiver
      if (!adminUserId.value && userData.token) {
        // Lógica de fallback (ex: decodificar token)
      }

    } catch (e) {
      console.error("Erro ao ler dados da sessão:", e);
    }
  }
};


// Ciclo de Vida
onMounted(() => {
  loadAdminData(); // Carrega os dados do admin primeiro
  fetchCompetencias();
});
</script>

<template>
  <div class="pa-4">
    <VRow class="mb-4 align-center">
      <VCol cols="12" md="6">
        <h1 class="text-h4">Gerenciar Competências</h1>
      </VCol>
      <VCol cols="12" md="6" class="d-flex justify-end">
        <VBtn 
          color="primary" 
          @click="dialogCreate = true" 
          prepend-icon="mdi-plus-box"
        >
          Abrir Nova Competência
        </VBtn>
      </VCol>
    </VRow>

    <VAlert v-if="successMessage" type="success" variant="tonal" class="mb-4" closable>
      {{ successMessage }}
    </VAlert>
    <VAlert v-if="errorMessage" type="error" variant="tonal" class="mb-4" closable>
      {{ errorMessage }}
    </VAlert>

    <VCard class="rounded-lg">
      <VDataTable
        :headers="headers"
        :items="competencias"
        :loading="isLoading"
        item-value="compId"
        class="elevation-1"
        no-data-text="Nenhuma competência encontrada."
      >
        <template #item.status="{ item }">
          <VChip 
            :color="getStatus(item) === 'Aberta' ? 'green' : 'red'" 
            variant="tonal" 
            size="small"
          >
            {{ getStatus(item) }}
          </VChip>
        </template>
        
        <template #item.nome="{ item }">
          <strong>{{ formatarNome(item) }}</strong>
        </template>

        <template #item.dataAbertura="{ item }">
          <span>{{ formatarData(item.dataAbertura) }}</span>
        </template>
        <template #item.dataFechamento="{ item }">
          <span>{{ formatarData(item.dataFechamento) }}</span>
        </template>

        <template #item.actions="{ item }">
          <VBtn
            v-if="!item.dataFechamento"
            color="warning"
            variant="tonal"
            size="small"
            @click="openCloseConfirm(item)"
            prepend-icon="mdi-lock"
          >
            Fechar
          </VBtn>
          <VChip
            v-else
            color="grey"
            variant="text"
            size="small"
          >
            Fechada
          </VChip>
        </template>
      </VDataTable>
    </VCard>

    <VDialog v-model="dialogCreate" max-width="500px">
      <VCard>
        <VCardTitle>Abrir Nova Competência</VCardTitle>
        <VCardText>
          <VAlert v-if="createError" type="error" variant="tonal" class="mb-4">
            {{ createError }}
          </VAlert>
          
          <VRow>
            <VCol cols="12" sm="6">
              <VTextField
                label="Ano"
                v-model.number="newCompetenciaForm.ano"
                type="number"
                :min="2020"
              />
            </VCol>
            <VCol cols="12" sm="6">
              <VTextField
                label="Mês"
                v-model.number="newCompetenciaForm.mes"
                type="number"
                :min="1"
                :max="12"
              />
            </VCol>
          </VRow>
          <p class="text-caption text-medium-emphasis mt-2">
            Nota: O usuário '{{ adminUserName }}' será registrado como o responsável pela abertura.
          </p>
        </VCardText>
        <VCardActions>
          <VSpacer />
          <VBtn text @click="dialogCreate = false">Cancelar</VBtn>
          <VBtn 
            color="primary" 
            @click="handleAbrirCompetencia" 
            :loading="isSubmittingCreate"
          >
            Abrir Competência
          </VBtn>
        </VCardActions>
      </VCard>
    </VDialog>

    <VDialog v-model="dialogCloseConfirmVisible" max-width="500px">
      <VCard>
        <VCardTitle>Confirmar Fechamento</VCardTitle>
        <VCardText v-if="itemToClose">
          Você tem certeza que deseja fechar a competência 
          <strong>{{ formatarNome(itemToClose) }}</strong>?
          <br />
          <strong class="text-warning">
            Esta ação não pode ser desfeita.
          </strong>
          Novos gastos não poderão ser adicionados a esta competência.
        </VCardText>
        <VCardActions>
          <VSpacer />
          <VBtn text @click="dialogCloseConfirmVisible = false; itemToClose = null;">Cancelar</VBtn>
          <VBtn 
            color="warning" 
            @click="handleFecharCompetencia" 
            :loading="isSubmittingClose"
          >
            Sim, Fechar
          </VBtn>
        </VCardActions>
      </VCard>
    </VDialog>

  </div>
</template>