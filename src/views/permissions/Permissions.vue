<script setup lang="ts">
import { ref, onMounted } from 'vue';
import api from '@/services/api';
import { PhCheck, PhX, PhPencilSimple, PhTrash } from "@phosphor-icons/vue";

// Tipos para os dados
interface Solicitacao {
  solicitacaoAcessoId: number;
  nomeCompleto: string;
  email: string;
  perfilDesejadoId: number;
  status: string;
}
// Interface para os Usuários
interface Usuario {
  userId: number;
  nome: string;
  email: string;
  perfilId: number;
  perfilNome: string;
  setorId: number;
}

// Variáveis de Estado (Solicitações)
const solicitacoes = ref<Solicitacao[]>([]);
const isLoadingSolicitacoes = ref(true);
const solicitacoesError = ref('');

// Variáveis de Estado (Usuários)
const usuarios = ref<Usuario[]>([]);
const isLoadingUsuarios = ref(true);
const usuariosError = ref('');

// ID do Admin
const adminId = ref<number | null>(null);

// "Tradutor" de Perfil
const formatarPerfilId = (id: number) => {
  switch (id) {
    case 1: return 'ADMIN';
    case 2: return 'Gestor SEED';
    case 3: return 'Diretor IE';
    case 4: return 'Analista Compras';
    case 5: return 'Usuário';
    case 6: return 'RH';
    default: return 'Desconhecido';
  }
};

const headersSolicitacoes = [
  { title: 'Usuário', key: 'nomeCompleto' },
  { title: 'Email', key: 'email' },
  { title: 'Perfil Desejado', key: 'perfilDesejadoId' },
  { title: 'Ações', key: 'actions', sortable: false, align: 'end' as const },
];

const headersUsuarios = [
  { title: 'Usuário', key: 'nome' },
  { title: 'Email', key: 'email' },
  { title: 'Cargo Atual', key: 'perfilNome' },
  { title: 'Ações', key: 'actions', sortable: false, align: 'end' as const },
];

// Funções de Ação
const getAdminId = (): number | null => {
  if (adminId.value) return adminId.value;
  const sessionData = localStorage.getItem('user_session');
  if (sessionData) {
    const userData = JSON.parse(sessionData);
    if (userData.userId) {
      adminId.value = userData.userId;
      return adminId.value;
    }
  }
  return null; 
};

const handleAnalyse = async (item: Solicitacao, newStatus: 'APROVADO' | 'REPROVADO') => {
  const currentAdminId = getAdminId();
  if (!currentAdminId) {
    solicitacoesError.value = "Erro: ID do administrador não encontrado. Faça login novamente.";
    return;
  }
  const body = { status: newStatus, analisadoPorId: currentAdminId };

  try {
    await api.patch(`/api/v1/solicitacoes-acesso/${item.solicitacaoAcessoId}/analise`, body);
    solicitacoes.value = solicitacoes.value.filter(
      s => s.solicitacaoAcessoId !== item.solicitacaoAcessoId
    );
  } catch (error: any) {
    console.error(`Erro ao ${newStatus}:`, error);
    if (error.response && error.response.data?.error) {
      solicitacoesError.value = error.response.data.error;
    } else {
      solicitacoesError.value = `Não foi possível processar a solicitação.`;
    }
  }
};

const handleApprove = (item: Solicitacao) => {
  handleAnalyse(item, 'APROVADO');
};
const handleDeny = (item: Solicitacao) => {
  handleAnalyse(item, 'REPROVADO');
};

// Funções de Ação (Usuários)
const handleEdit = (item: Usuario) => {
  console.log("EDITAR:", item.userId);
  alert(`Editar usuário: ${item.nome}. (Funcionalidade em breve)`);
  // Em breve: Abrir um Pop-up/Modal para edição
};

const handleDelete = async (item: Usuario) => {
  console.log("DELETAR:", item.userId);
  if (confirm(`Tem certeza que deseja deletar o usuário ${item.nome}?`)) {
    try {
      // Chama o endpoint DELETE
      await api.delete(`/api/v1/usuarios/${item.userId}`);
      
      // Remove o usuário da tabela do frontend
      usuarios.value = usuarios.value.filter(
        u => u.userId !== item.userId
      );
    } catch (error) {
      console.error("Erro ao deletar usuário:", error);
      usuariosError.value = "Não foi possível deletar o usuário.";
    }
  }
};

// Funções de Busca de Dados
const fetchSolicitacoes = async () => {
  isLoadingSolicitacoes.value = true;
  solicitacoesError.value = '';
  try {
    const response = await api.get('/api/v1/solicitacoes-acesso?status=PENDENTE');
    solicitacoes.value = response.data;
  } catch (error: any) {
    solicitacoesError.value = "Não foi possível carregar as solicitações.";
  } finally {
    isLoadingSolicitacoes.value = false;
  }
};

// Função para buscar os usuários
const fetchUsuarios = async () => {
  isLoadingUsuarios.value = true;
  usuariosError.value = '';
  try {
    // Chama o endpoint GET
    const response = await api.get('/api/v1/usuarios');
    usuarios.value = response.data;
  } catch (error: any) {
    usuariosError.value = "Não foi possível carregar os usuários do sistema.";
  } finally {
    isLoadingUsuarios.value = false;
  }
};

// Chama AMBAS as funções assim que a página carregar
onMounted(() => {
  getAdminId(); 
  fetchSolicitacoes();
  fetchUsuarios();
});
</script>

<template>
  <div class="permissions-page">
    <h1 class="text-h4 mb-4">Gerenciar Perfis e Usuários</h1>

    <VCard class="mb-6">
      <VCardTitle>Solicitações Pendentes</VCardTitle>
      
      <VCardText>
        <div v-if="isLoadingSolicitacoes" class="text-center">
          <VProgressCircular indeterminate color="primary" />
          <p>Carregando solicitações...</p>
        </div>

        <VAlert v-if="solicitacoesError && !isLoadingSolicitacoes" type="error" variant="tonal" class="mb-4">
          {{ solicitacoesError }}
        </VAlert>

        <VDataTable
          v-if="!isLoadingSolicitacoes"
          :headers="headersSolicitacoes"
          :items="solicitacoes"
          item-value="solicitacaoAcessoId"
          class="elevation-1"
          no-data-text="Nenhuma solicitação pendente encontrada."
        >
          <template #item.perfilDesejadoId="{ item }">
            <span>{{ formatarPerfilId(item.perfilDesejadoId) }}</span>
          </template>

          <template #item.actions="{ item }">
            <VBtn icon color="green" variant="text" size="small" @click="handleApprove(item)" title="Aprovar">
              <PhCheck :size="20" />
            </VBtn>
            <VBtn icon color="red" variant="text" size="small" @click="handleDeny(item)" title="Negar">
              <PhX :size="20" />
            </VBtn>
          </template>
        </VDataTable>
      </VCardText>
    </VCard>

    <VCard>
      <VCardTitle>Usuários do Sistema</VCardTitle>
      
      <VCardText>
        <div v-if="isLoadingUsuarios" class="text-center">
          <VProgressCircular indeterminate color="primary" />
          <p>Carregando usuários...</p>
        </div>

        <VAlert v-if="usuariosError && !isLoadingUsuarios" type="error" variant="tonal" class="mb-4">
          {{ usuariosError }}
        </VAlert>

        <VDataTable
          v-if="!isLoadingUsuarios"
          :headers="headersUsuarios"
          :items="usuarios"
          item-value="userId"
          class="elevation-1"
          no-data-text="Nenhum usuário encontrado no sistema."
        >
          <template #item.actions="{ item }">
            <VBtn
              icon
              color="blue"
              variant="text"
              size="small"
              @click="handleEdit(item)"
              title="Editar"
            >
              <PhPencilSimple :size="20" />
            </VBtn>
            <VBtn
              icon
              color="red"
              variant="text"
              size="small"
              @click="handleDelete(item)"
              title="Deletar"
            >
              <PhTrash :size="20" />
            </VBtn>
          </template>
        </VDataTable>

      </VCardText>
    </VCard>
  </div>
</template>

<style scoped>
</style>