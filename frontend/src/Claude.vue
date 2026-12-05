<script setup>
import { inject, onMounted, ref } from 'vue'
import Icone from './Icone.vue'
import { api } from './api.js'
import { dataHora } from './formato.js'

// Claude (H11): as duas contas que dão a IA do Acervo, do Flashcards e do Streaming. Mostra o uso das
// janelas de 5 horas e da semana e troca a conta que os apps usam; a troca é sempre à mão.
const recado = inject('recado')

const contas = ref(null)
const erro = ref('')
const ocupado = ref(false)
const colando = ref('') // id da conta com o campo do token aberto
const token = ref('')

const QUASE_NO_FIM = 0.9

// 05/12: mais contas (a 3ª, a 4ª…), cada uma com nome; o id sai do nome.
const nova = ref({ aberta: false, nome: '', token: '' })
const idDoNome = (n) => n.normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-+|-+$/g, '').slice(0, 30)
async function adicionar() {
  const id = idDoNome(nova.value.nome)
  if (!id) return recado('Dê um nome para a conta.', true)
  if (contas.value?.some((c) => c.id === id)) return recado('Já existe uma conta com esse nome.', true)
  if (await mudar('PUT', `/api/claude/contas/${id}`, { token: nova.value.token, nome: nova.value.nome.trim() }, `Conta ${nova.value.nome.trim()} guardada.`)) nova.value = { aberta: false, nome: '', token: '' }
}
function apagar(c) {
  if (confirm(`Apagar a conta ${c.nome} do Hub? O token sai daqui (a conta no Claude continua).`)) mudar('DELETE', `/api/claude/contas/${c.id}`, undefined, `Conta ${c.nome} apagada.`)
}

async function carregar() {
  ocupado.value = true
  try {
    // Medir chama o Claude de cada conta: leva uns segundos.
    contas.value = (await api('/api/claude?medir=1', { tempo: 90000 })).contas
    erro.value = ''
  } catch (e) {
    erro.value = e.status === 0 ? 'Sem conexão: o painel só abre na rede de casa.' : e.message
  } finally {
    ocupado.value = false
  }
}

async function mudar(metodo, caminho, corpo, texto) {
  ocupado.value = true
  try {
    contas.value = (await api(caminho, { metodo, corpo, tempo: 90000 })).contas
    recado(texto)
    return true
  } catch (e) {
    recado(e.message, true)
    return false
  } finally {
    ocupado.value = false
  }
}

function usar(c) {
  mudar('POST', '/api/claude/ativa', { conta: c.id }, `Os apps passam a usar a conta ${c.nome} na próxima tarefa.`)
}

function abrirCampo(c) {
  colando.value = colando.value === c.id ? '' : c.id
  token.value = ''
}

async function guardar(c) {
  if (await mudar('PUT', `/api/claude/contas/${c.id}`, { token: token.value }, `Token da conta ${c.nome} guardado.`)) {
    colando.value = ''
    token.value = ''
  }
}

const pct = (u) => Math.round(u * 100)

// Ritmo: a janela começa N horas antes de zerar. O "ideal" é a fração do tempo que já passou — usando
// nessa velocidade, chega a 100% bem na hora de zerar. Daí sai a projeção: nesse ritmo, quando acaba.
const HORA = 3600000
const JANELAS = [
  { nome: '5 horas', chave: 'cinco_horas', horas: 5, por: 'hora', passo: HORA },
  { nome: 'Semana', chave: 'semana', horas: 168, por: 'dia', passo: 24 * HORA },
]

function antecedencia(ms) {
  const h = ms / HORA
  if (h >= 24) {
    const d = Math.round(h / 24)
    return `${d} ${d === 1 ? 'dia' : 'dias'}`
  }
  if (h >= 1) return `${Math.round(h)} h`
  return `${Math.max(1, Math.round(ms / 60000))} min`
}

function ritmo(j, v, medidoEm) {
  if (!v?.zera_em) return null
  const fim = new Date(v.zera_em).getTime()
  const total = j.horas * HORA
  const inicio = fim - total
  const agora = medidoEm ? new Date(medidoEm).getTime() : Date.now()
  const decorrido = Math.min(1, Math.max(0, (agora - inicio) / total))
  const r = { ideal: decorrido, estado: 'ok', texto: '' }
  if (v.uso >= 1) return r
  if (decorrido < 0.03) {
    r.texto = 'A janela acabou de começar; a previsão aparece depois de um tempo de uso.'
    return r
  }
  const idealTxt = `o ideal agora seria ${pct(decorrido)}%`
  const previsto = v.uso / decorrido
  if (previsto > 1) {
    const acaba = inicio + (agora - inicio) / v.uso
    const sobra = (1 - v.uso) / ((fim - agora) / j.passo)
    r.estado = 'acima'
    r.texto = `Acima do ritmo: ${idealTxt}. Assim acaba ${dataHora(new Date(acaba).toISOString())}, ${antecedencia(fim - acaba)} antes de zerar. Para durar até lá, use até ${Math.max(0, sobra * 100).toLocaleString('pt-BR', { maximumFractionDigits: sobra < 0.1 ? 1 : 0 })}% por ${j.por}.`
  } else {
    r.texto = `Dentro do ritmo: ${idealTxt}. Assim termina em ~${pct(previsto)}%; ainda dá para usar mais ${pct(decorrido - v.uso)} pontos agora sem passar do ideal.`
  }
  return r
}

function zera(iso) {
  if (!iso) return ''
  const d = new Date(iso)
  const hoje = new Date().toLocaleDateString('pt-BR', { timeZone: 'America/Sao_Paulo' })
  const dia = d.toLocaleDateString('pt-BR', { timeZone: 'America/Sao_Paulo' })
  const hora = d.toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit', timeZone: 'America/Sao_Paulo' })
  return dia === hoje ? `zera às ${hora}` : `zera ${dataHora(iso)}`
}

const data = (iso) => new Date(iso).toLocaleDateString('pt-BR', { day: 'numeric', month: 'short', year: 'numeric', timeZone: 'America/Sao_Paulo' })

onMounted(carregar)
</script>

<template>
  <div class="pagina">
    <div class="topo-pagina">
      <h1>Claude</h1>
      <button class="botao discreto icone" :disabled="ocupado" aria-label="Medir de novo" title="Medir de novo" @click="carregar"><Icone nome="atualizar" /></button>
    </div>
    <p class="suave explicacao">
      As contas que dão a IA do Acervo, do Flashcards e do Streaming. Os apps usam a conta ativa; a troca vale na próxima tarefa, sem reiniciar nada. O uso
      é da conta inteira: inclui o que você usa no Mac e no app do Claude.
    </p>

    <div v-if="erro" class="aviso">{{ erro }}</div>
    <p v-else-if="!contas" class="suave">Medindo as contas…</p>

    <div class="quadros contas">
    <section v-for="c in contas" :key="c.id" class="cartao cheio conta" :class="{ ativa: c.ativa }">
      <div class="cabeca">
        <h2>{{ c.nome }} <span v-if="c.ativa" class="etiqueta verde">Ativa</span></h2>
        <button v-if="c.configurada && !c.ativa" class="botao primario" :disabled="ocupado" @click="usar(c)">Usar esta conta</button>
      </div>

      <template v-if="c.configurada">
        <div v-if="c.erro" class="aviso">{{ c.erro }}</div>
        <template v-if="c.uso">
          <p v-if="c.uso.esgotada" class="aviso">Limite esgotado: o Claude recusa as tarefas desta conta até a janela zerar.</p>
          <div
            v-for="j in JANELAS.map((x) => ({ ...x, v: c.uso[x.chave], r: ritmo(x, c.uso[x.chave], c.medido_em) }))"
            :key="j.nome"
            class="janela"
            :class="{ fim: j.v.uso >= QUASE_NO_FIM }"
          >
            <div class="topo">
              <span>{{ j.nome }}</span>
              <span class="valor">{{ pct(j.v.uso) }}% · {{ zera(j.v.zera_em) }}</span>
            </div>
            <div class="barra">
              <div class="trilha" role="meter" :aria-label="`${c.nome}, ${j.nome}`" aria-valuemin="0" aria-valuemax="100" :aria-valuenow="pct(j.v.uso)">
                <div class="preenchido" :style="{ width: `${Math.min(1, j.v.uso) * 100}%` }" />
              </div>
              <div v-if="j.r" class="ideal" :style="{ left: `${j.r.ideal * 100}%` }" :title="`Ideal agora: ${pct(j.r.ideal)}%`" />
            </div>
            <p v-if="j.r?.texto" class="ritmo pequeno" :class="j.r.estado">{{ j.r.texto }}</p>
          </div>
        </template>
        <p class="suave pequeno rodape">
          <template v-if="c.medido_em">Medido {{ dataHora(c.medido_em) }} · </template>
          Token gravado em {{ data(c.gravado_em) }}, vence em {{ data(c.vence_em) }}
          · <button class="link" @click="abrirCampo(c)">Trocar token</button>
          <template v-if="c.extra && !c.ativa"> · <button class="link" @click="apagar(c)">Apagar</button></template>
        </p>
      </template>
      <p v-else class="suave pequeno">Sem token ainda.</p>

      <form v-if="!c.configurada || colando === c.id" class="colar" @submit.prevent="guardar(c)">
        <p class="suave pequeno">No terminal do Mac, logado na conta {{ c.nome }}, rode <code>claude setup-token</code> e cole aqui o token que ele mostrar.</p>
        <div class="linha-do-campo">
          <input v-model="token" class="campo" type="password" placeholder="sk-ant-oat01-…" autocomplete="off" spellcheck="false" :aria-label="`Token da conta ${c.nome}`" />
          <button class="botao" :disabled="ocupado || !token.trim()">Guardar</button>
        </div>
      </form>
    </section>

    <section v-if="contas" class="cartao cheio conta nova" data-nova-conta>
      <div class="cabeca"><h2>Outra conta</h2></div>
      <p v-if="!nova.aberta" class="suave pequeno">Guarde aqui uma 3ª, 4ª conta do Claude para medir o uso e poder usar.
        <button class="link" @click="nova.aberta = true">Adicionar conta</button></p>
      <form v-else class="colar" @submit.prevent="adicionar">
        <p class="suave pequeno">No terminal do Mac, logado nessa conta, rode <code>claude setup-token</code> e cole aqui o token que ele mostrar.</p>
        <input v-model="nova.nome" class="campo" type="text" placeholder="Nome da conta (ex.: Conta 3)" aria-label="Nome da conta nova" />
        <div class="linha-do-campo">
          <input v-model="nova.token" class="campo" type="password" placeholder="sk-ant-oat01-…" autocomplete="off" spellcheck="false" aria-label="Token da conta nova" />
          <button class="botao" :disabled="ocupado || !nova.token.trim() || !nova.nome.trim()">Guardar</button>
        </div>
      </form>
    </section>
    </div>
  </div>
</template>

<style scoped>
.explicacao {
  margin: 0 0 14px;
  font-size: 14px;
  line-height: 1.5;
}

.conta {
  display: grid;
  gap: 10px;
  margin-bottom: 14px;
}

.conta.ativa {
  border-color: var(--azul);
}

.cabeca {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 8px 12px;
}

.cabeca h2 {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 0;
}

.topo {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 12px;
  margin-bottom: 6px;
}

.valor {
  color: var(--texto-suave);
  font-size: 13.5px;
  font-variant-numeric: tabular-nums;
  text-align: right;
}

.trilha {
  height: 8px;
  border-radius: 999px;
  background: var(--azul-fundo);
  overflow: hidden;
}

.barra {
  position: relative;
}

.ideal {
  position: absolute;
  top: -4px;
  bottom: -4px;
  width: 3px;
  margin-left: -1.5px;
  border-radius: 2px;
  background: var(--r-verde);
  box-shadow: 0 0 0 1.5px var(--fundo);
}

.ritmo {
  margin: 6px 0 0;
  line-height: 1.45;
  color: var(--texto-suave);
}

.ritmo.ok::before,
.ritmo.acima::before {
  content: '';
  display: inline-block;
  width: 8px;
  height: 8px;
  margin-right: 6px;
  border-radius: 50%;
  background: var(--r-verde);
}

.ritmo.acima::before {
  background: var(--r-laranja);
}

.preenchido {
  height: 100%;
  min-width: 4px;
  border-radius: 999px;
  background: var(--azul);
}

.fim .trilha {
  background: var(--vermelho-fundo);
}

.fim .preenchido {
  background: var(--vermelho);
}

.rodape {
  margin: 0;
}

.link {
  padding: 0;
  border: 0;
  background: none;
  color: var(--link);
  font: inherit;
  cursor: pointer;
  text-decoration: underline;
}

.nova .colar { display: grid; gap: 8px; }

.colar p {
  margin: 0 0 8px;
}

.linha-do-campo {
  display: flex;
  gap: 8px;
}

.linha-do-campo .campo {
  flex: 1;
  min-width: 0;
}
</style>
