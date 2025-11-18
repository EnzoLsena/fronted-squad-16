<script setup lang="ts">
import { ref, onMounted, computed, watch } from 'vue';
import api from '@/services/api';

// Tipos
interface Gasto {
  gastoId: number;
  valor: number;
  dataCadastro: string; 
  compId: number;
  setorId: number;
  aprovadorId: number | null;
  comboId: number | null;
  solicitCompra: number | null; // No DTO era 'solicitacaoId', mas no Gasto é 'solicitCompra'
}

interface Competencia {
  compId: number;
  ano: number;
  mes: number;
  dataAbertura: string | null;
  dataFechamento: string | null;
  abertaPor: number;
  fechadaPor: number | null;
}

interface Setor {
  setorId: number;
  nome: string;
  tipoCodigo: string;
  setorPaiId: number | null;
}

interface Usuario {
  userId: number;
  nome: string;
}

// Interfaces para "tradução" da coluna Item
interface Combo {
  comboId: number;
  descricao: string;
}

interface SolicitacaoCompra {
  solicitacaoId: number;
  justificativa: string;
}

// Variáveis de Estado
const gastos = ref<Gasto[]>([]);
const isLoading = ref(true);
const errorMessage = ref('');

// Filtros
const competencias = ref<Competencia[]>([]);
const selectedCompetenciaId = ref<number | null>(null);
const isLoadingCompetencias = ref(true);

const setores = ref<Setor[]>([]);
const selectedSetorId = ref<number | null>(null);
const isLoadingSetores = ref(true);

// "Listas de Tradução"
const usuarios = ref<Usuario[]>([]);
// Listas para a coluna "Item"
const combos = ref<Combo[]>([]);
const solicitacoes = ref<SolicitacaoCompra[]>([]);


// Definição da Tabela
const headers = [
  { title: 'ID Transação', key: 'gastoId' },
  { title: 'Item', key: 'item' }, // Agora vai ser 100% formatado
  { title: 'Valor', key: 'valor' },
  { title: 'Setor', key: 'setorId' },
  { title: 'Data', key: 'dataCadastro' },
  { title: 'Aprovado por', key: 'aprovadorId' },
];

// Funções de Busca

const fetchGastos = async () => {
  isLoading.value = true;
  errorMessage.value = '';

  const params: any = {};
  if (selectedCompetenciaId.value) params.compId = selectedCompetenciaId.value;
  if (selectedSetorId.value) params.setorId = selectedSetorId.value;

  try {
    const response = await api.get('/api/v1/gastos', { params });
    gastos.value = response.data;
  } catch (error: any) {
    console.error("Erro ao buscar gastos:", error);
    errorMessage.value = "Não foi possível carregar os gastos recentes.";
  } finally {
    isLoading.value = false;
  }
};

const fetchCompetencias = async () => {
  isLoadingCompetencias.value = true;
  try {
    const response = await api.get<Competencia[]>('/api/v1/competencias');
    competencias.value = response.data;

    if (competencias.value.length > 0) {
      const abertas = competencias.value.filter(c => c.dataFechamento === null);
      const sorted = [...competencias.value].sort((a, b) => b.ano - a.ano || b.mes - a.mes);
      
      if (abertas.length > 0) {
        selectedCompetenciaId.value = abertas[0].compId;
      } else if (sorted.length > 0) {
        selectedCompetenciaId.value = sorted[0].compId;
      }
    }
  } catch (error) {
    console.error("Erro ao buscar competências:", error);
  } finally {
    isLoadingCompetencias.value = false;
  }
};

const fetchSetores = async () => {
  isLoadingSetores.value = true;
  try {
    const response = await api.get<Setor[]>('/api/v1/setores');
    setores.value = response.data;
  } catch (error) {
    console.error("Erro ao buscar setores:", error);
  } finally {
    isLoadingSetores.value = false;
  }
};

const fetchUsuarios = async () => {
  try {
    const response = await api.get<Usuario[]>('/api/v1/usuarios');
    usuarios.value = response.data;
  } catch (error) {
    console.error("Erro ao buscar usuários:", error);
  }
};

// Funções para buscar Combos e Solicitações
const fetchCombos = async () => {
  try {
    const response = await api.get<Combo[]>('/api/v1/combos');
    combos.value = response.data;
  } catch (error) {
    console.error("Erro ao buscar combos:", error);
  }
};

const fetchSolicitacoes = async () => {
  try {
    const response = await api.get<SolicitacaoCompra[]>('/api/v1/solicitacoes');
    solicitacoes.value = response.data;
  } catch (error) {
    console.error("Erro ao buscar solicitações:", error);
  }
};

// Watchers (Observadores)
watch(selectedCompetenciaId, (newCompId, oldCompId) => {
  if (newCompId !== oldCompId) fetchGastos();
});

watch(selectedSetorId, (newSetorId, oldSetorId) => {
  if (newSetorId !== oldSetorId) fetchGastos();
});


// Funções de Formatação

const formatarValor = (valor: number) => {
  return valor.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
};

const formatarData = (dataISO: string) => {
  const data = new Date(dataISO);
  return data.toLocaleString('pt-BR', {
    day: '2-digit', month: '2-digit', year: 'numeric',
    hour: '2-digit', minute: '2-digit',
  });
};

const formatarSetor = (setorId: number) => {
  if (setores.value.length === 0) return `ID ${setorId}`;
  const setor = setores.value.find(s => s.setorId === setorId);
  return setor ? setor.nome : `ID ${setorId}`;
};

const formatarItem = (gasto: Gasto) => {
  // Se for um Combo
  if (gasto.comboId) {
    if (combos.value.length === 0) return `Combo ID: ${gasto.comboId}`;
    const combo = combos.value.find(c => c.comboId === gasto.comboId);
    return combo ? combo.descricao : `Combo ID: ${gasto.comboId}`; // Ex: "Materiais Gráficos"
  }
  
  // Se for uma Solicitação de Compra
  if (gasto.solicitCompra) {
    if (solicitacoes.value.length === 0) return `Solic. ID: ${gasto.solicitCompra}`;
    const solicitacao = solicitacoes.value.find(s => s.solicitacaoId === gasto.solicitCompra);
    return solicitacao ? solicitacao.justificativa : `Solic. ID: ${gasto.solicitCompra}`; // Ex: "Conta de Luz"
  }
  
  return 'Gasto Avulso';
};

const formatarAprovador = (aprovadorId: number | null) => {
  if (!aprovadorId) return 'Pendente';
  if (usuarios.value.length === 0) return `ID ${aprovadorId}`;
  const usuario = usuarios.value.find(u => u.userId === aprovadorId);
  return usuario ? usuario.nome : `ID ${aprovadorId}`;
};

const mesesDoAno = [
  'Janeiro', 'Fevereiro', 'Março', 'Abril', 'Maio', 'Junho',
  'Julho', 'Agosto', 'Setembro', 'Outubro', 'Novembro', 'Dezembro'
];
const formatarCompetenciaLabel = (comp: Competencia) => {
  if (!comp) return '';
  const nomeMes = mesesDoAno[comp.mes - 1] || 'Mês Inválido';
  return `${nomeMes}, ${comp.ano}`;
};

// Propriedades Computadas (para os Dropdowns)
const competenciaOptions = computed(() => {
  return competencias.value.map(comp => ({
    title: formatarCompetenciaLabel(comp),
    value: comp.compId,
  }));
});

const setorOptions = computed(() => {
  const options: { title: string, value: number | null }[] = setores.value.map(setor => ({
    title: setor.nome,
    value: setor.setorId,
  }));
  options.unshift({ title: 'Todos os setores', value: null as number | null });
  return options;
});


// Ciclo de Vida
onMounted(() => {
  // Busca tudo em paralelo
  fetchCompetencias();
  fetchSetores();
  fetchUsuarios();
  fetchCombos();
  fetchSolicitacoes();
  fetchGastos(); 
});
</script>

<template>
  <div class="dashboard-page pa-4">
    
    <VRow class="mb-4 align-center">
      <VCol cols="12" md="6">
        <h1 class="text-h4">Transações</h1>
      </VCol>
      <VCol cols="12" md="6" class="d-flex justify-end">
        <VSelect
          label="Competência"
          :items="competenciaOptions"
          v-model="selectedCompetenciaId"
          :loading="isLoadingCompetencias"
          variant="outlined"
          density="compact"
          style="max-width: 250px;"
          hide-details
        />
      </VCol>
    </VRow>

    <VRow>
      <VCol cols="12" md="4">
        <VCard elevation="2" class="pa-4 rounded-lg">
          <div class="text-caption text-medium-emphasis">Total de transações este mês</div>
          <div class="text-h5 font-weight-bold mt-1">R$ 125.430,00</div>
          <div class="text-caption text-green mt-1">+12.5% comparado ao mês anterior</div>
        </VCard>
      </VCol>
      <VCol cols="12" md="4">
        <VCard elevation="2" class="pa-4 rounded-lg">
          <div class="text-caption text-medium-emphasis">Total de transações / mês anterior</div>
          <div class="text-h5 font-weight-bold mt-1">R$ 80.793,18</div>
          <div class="text-caption text-red mt-1">-7.85% comparado ao mês anterior</div>
        </VCard>
      </VCol>
      <VCol cols="12" md="4">
        <VCard elevation="2" class="pa-4 rounded-lg">
          <div class="text-caption text-medium-emphasis">Total de gastos adicionais</div>
          <div class="text-h5 font-weight-bold mt-1">R$ 15.010,74</div>
          <div class="text-caption text-medium-emphasis mt-1">+0.0% comparado ao mês anterior</div>
        </VCard>
      </VCol>
    </VRow>

    <VCard class="mt-6 rounded-lg">
      <VCardTitle>
        Gastos Recentes
      </VCardTitle>
      <VCardText>
        <VRow class="mb-2">
          <VCol cols="12" md="8">
            <VTextField
              label="Pesquisar..."
              variant="outlined"
              density="compact"
              hide-details
              disabled
            />
          </VCol>
          <VCol cols="12" md="4">
            <VSelect
              label="Todos os setores"
              :items="setorOptions"
              v-model="selectedSetorId"
              :loading="isLoadingSetores"
              variant="outlined"
              density="compact"
              hide-details
              clearable 
            />
          </VCol>
        </VRow>
        
        <VAlert v-if="errorMessage" type="error" variant="tonal" class="mb-4">
          {{ errorMessage }}
        </VAlert>
        
        <VDataTable
          :headers="headers"
          :items="gastos"
          :loading="isLoading"
          item-value="gastoId"
          class="elevation-1"
          no-data-text="Nenhum gasto encontrado."
        >
          <template #item.valor="{ item }">
            <span>{{ formatarValor(item.valor) }}</span>
          </template>
          <template #item.setorId="{ item }">
            <span>{{ formatarSetor(item.setorId) }}</span>
          </template>
          <template #item.dataCadastro="{ item }">
            <span>{{ formatarData(item.dataCadastro) }}</span>
          </template>
          
          <template #item.item="{ item }">
            <span>{{ formatarItem(item) }}</span>
          </template>

          <template #item.aprovadorId="{ item }">
            <span>{{ formatarAprovador(item.aprovadorId) }}</span>
          </template>
        </VDataTable>

      </VCardText>
    </VCard>
  </div>
</template>