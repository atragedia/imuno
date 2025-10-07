<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Quiz Imunologia - Avaliação pra Turma (30 pontos)</title>
<style>
body {font-family:'Segoe UI',Arial,sans-serif;background:#f6f8fa;color:#222;margin:0;padding:0;}
.container {max-width:820px;margin:auto;background:#fff;box-shadow:0 2px 14px rgba(0,0,0,0.08);border-radius:10px;padding:30px 24px;margin-top:36px;}
h1{text-align:center;color:#117a8b;}
button{background:#117a8b;color:#fff;border:none;padding:12px 24px;border-radius:7px;font-size:1.1rem;margin:16px auto;display:block;cursor:pointer;transition:background 0.2s;}
button:hover{background:#0e606b;}
.question-text{font-size:1.18rem;margin-bottom:18px;color:#1b4f72;}
.options label{display:block;background:#f4f6f9;padding:12px 14px;margin-bottom:10px;border-radius:6px;cursor:pointer;}
.feedback{margin-top:14px;font-weight:bold;border-radius:6px;padding:12px;display:none;}
.correct{background:#e9f7ef;color:#155724;border:1px solid #c3e6cb;}
.incorrect{background:#fdecea;color:#7a1f1f;border:1px solid #f5c6cb;}
.result-list{margin-top:20px;}
.result-item{background:#f9f9f9;padding:10px;border-radius:6px;margin-bottom:10px;}
.small{font-size:0.95rem;color:#555;}
</style>
</head>
<body>
<div class="container" id="main">
  <h1>Quiz de Imunologia — Avaliação pra Turma<br>(Total: 30 pontos)</h1>
  <p style="text-align:center;color:#555;">Avaliação dos principais conteúdos: leucócitos, inflamação, complemento, MHC, citocinas, hipersensibilidades e memória imunológica.<br><strong>17 questões — total de 30 pontos</strong></p>
  <button id="start">Iniciar Avaliação</button>
</div>
<script>
const data = [
  {text:'Qual leucócito é tipicamente encontrado em maior percentual no sangue periférico normal e aumenta em infecções bacterianas agudas?',options:[
    {text:'Linfócitos',value:'a'},
    {text:'Eosinófilos',value:'b'},
    {text:'Monócitos',value:'c'},
    {text:'Basófilos',value:'d'},
    {text:'Neutrófilos',value:'e'}],correct:'e',explanation:'Neutrófilos são 40–60% dos leucócitos e aumentam (desvio à esquerda) em infecção bacteriana aguda.'},

  {text:'Qual célula tecidual atua como sentinela, captura antígenos nos tecidos e migra para linfonodos para ativar linfócitos T?',options:[
    {text:'Macrófago',value:'a'},
    {text:'Célula dendrítica',value:'b'},
    {text:'Neutrófilo',value:'c'},
    {text:'Mastócito',value:'d'},
    {text:'Plasmócito',value:'e'}],correct:'b',explanation:'Células dendríticas capturam, processam e apresentam antígeno, migrando ao linfonodo para ativação de T.'},

  {text:'O que explica a resposta imune muito mais rápida e intensa em uma segunda exposição ao mesmo antígeno?',options:[
    {text:'Maior número de neutrófilos',value:'a'},
    {text:'Presença de células T reguladoras',value:'b'},
    {text:'Células B e T de memória',value:'c'},
    {text:'Ativação de mastócitos',value:'d'},
    {text:'Aumento do complemento',value:'e'}],correct:'c',explanation:'Células de memória B e T promovem resposta secundária mais rápida e potente.'},

  {text:'Assinale a diferença correta entre PAMPs e DAMPs:',options:[
    {text:'PAMPs são moléculas endógenas; DAMPs são de patógenos',value:'a'},
    {text:'PAMPs derivam de microrganismos; DAMPs derivam de células danificadas',value:'b'},
    {text:'Ambos são reconhecidos apenas por anticorpos',value:'c'},
    {text:'Só DAMPs levam à produção de citocinas',value:'d'},
    {text:'PAMPs são sempre peptídeos',value:'e'}],correct:'b',explanation:'PAMPs = padrões microbianos; DAMPs = sinais liberados por dano celular; ambos ativam receptores inatos.'},

  {text:'Qual é o principal mecanismo efetor das células NK contra células infectadas?',options:[
    {text:'Produção de anticorpos IgG',value:'a'},
    {text:'Fagocitose',value:'b'},
    {text:'Liberação de perforinas e granzimas',value:'c'},
    {text:'Ativação do complemento clássico',value:'d'},
    {text:'Neutralização por IgA',value:'e'}],correct:'c',explanation:'NKs liberam perforina (poro) e granzimas (apoptose) para matar células infectadas.'},

  {text:'Uma das funções do sistema complemento é: ',options:[
    {text:'Formar anticorpos de alta afinidade',value:'a'},
    {text:'Produzir citocinas anti-inflamatórias',value:'b'},
    {text:'Opsonização, quimiotaxia e formação de MAC',value:'c'},
    {text:'Diferenciação de linfócitos T no timo',value:'d'},
    {text:'Ativação de células NK diretamente',value:'e'}],correct:'c',explanation:'Complemento opsoniza (C3b), gera anafilotoxinas (C3a/C5a) e forma MAC para lise.'},

  {text:'Qual via do complemento é iniciada por anticorpos ligados a antígenos?',options:[
    {text:'Via alternativa',value:'a'},
    {text:'Via das lectinas',value:'b'},
    {text:'Via clássica',value:'c'},
    {text:'Via do interferon',value:'d'},
    {text:'Via fagocitária',value:'e'}],correct:'c',explanation:'Via clássica é ativada por complexos antígeno-anticorpo (IgM ou IgG).'}, 

  {text:'As principais citocinas inflamatórias incluem TNF, IL-1 e IL-6. Qual efeito sistêmico elas podem causar quando em excesso?',options:[
    {text:'Hipotermia prolongada',value:'a'},
    {text:'Aumento da produção de proteínas de fase aguda e febre',value:'b'},
    {text:'Inibição do complemento',value:'c'},
    {text:'Diminuição da expressão de MHC',value:'d'},
    {text:'Bloqueio da ação das células NK',value:'e'}],correct:'b',explanation:'TNF/IL-1/IL-6 induzem febre e aumento de proteínas de fase aguda (fígado).'},

  {text:'Qual consequência patológica pode ocorrer pela superprodução prolongada de citocinas (storm)?',options:[
    {text:'Melhora da perfusão tecidual',value:'a'},
    {text:'Choque séptico, dano multiorgão e trombose',value:'b'},
    {text:'Imunidade de longo prazo sem efeitos',value:'c'},
    {text:'Aumento apenas de IgA',value:'d'},
    {text:'Ativação exclusiva de linfócitos B',value:'e'}],correct:'b',explanation:'Tempestade de citocinas pode causar choque, falência de órgãos e coagulopatia.'},

  {text:'O "estado antiviral" em células vizinhas é principalmente induzido por:',options:[
    {text:'IL-10',value:'a'},
    {text:'IFN-α e IFN-β (interferons tipo I)',value:'b'},
    {text:'TNF-β',value:'c'},
    {text:'Complemento',value:'d'},
    {text:'IgE',value:'e'}],correct:'b',explanation:'IFN tipo I induzem resistência à replicação viral e aumentam expressão de MHC-I.'},

  {text:'Quais são os sinais cardinais da inflamação clássicos descritos desde Celsus?',options:[
    {text:'Febre, calafrios, sudorese',value:'a'},
    {text:'Rubor, calor, tumor, dor (e perda funcional)',value:'b'},
    {text:'Tosse, dispneia, hemoptise',value:'c'},
    {text:'Náusea, vômito e diarreia',value:'d'},
    {text:'Icterícia, colúria, aclorúria',value:'e'}],correct:'b',explanation:'Rubor, calor, tumor (edema), dor e perda da função são sinais da inflamação.'},

  {text:'A apresentação de antígeno via MHC classe I dirige-se preferencialmente a:',options:[
    {text:'Linfócitos B',value:'a'},
    {text:'Linfócitos T CD4+',value:'b'},
    {text:'Macrófagos apenas',value:'c'},
    {text:'Células NK',value:'d'},
    {text:'Linfócitos T CD8+',value:'e'}],correct:'e',explanation:'MHC-I apresenta peptídeos citosólicos a T CD8+ ativando resposta citotóxica.'},

  {text:'Onde os linfócitos T amadurecem durante o desenvolvimento?',options:[
    {text:'Medula óssea',value:'a'},
    {text:'Linfonodos',value:'b'},
    {text:'Timo',value:'c'},
    {text:'Baço',value:'d'},
    {text:'Pâncreas',value:'e'}],correct:'c',explanation:'Timócitos amadurecem no timo, onde ocorrem seleção positiva e negativa.'},

  {text:'Qual diferença chave na ativação entre linfócitos T CD4+, T CD8+ e linfócito B?',options:[
    {text:'T CD4+ reconhece MHC-I; T CD8+ reconhece MHC-II; B reconhece MHC-I',value:'a'},
    {text:'T CD4+ coordena via citocinas; T CD8+ é citotóxico; B diferencia em plasmócito produtor de anticorpos',value:'b'},
    {text:'Todos realizam fagocitose',value:'c'},
    {text:'Apenas B células secretam interferons',value:'d'},
    {text:'T CD8+ sempre precisa de ajuda de T CD4+ para ativação',value:'e'}],correct:'b',explanation:'T CD4+ = auxilia/coordena; T CD8+ = mata células infectadas; B = produz anticorpos.'},

  {text:'Qual imunoglobulina predomina nas mucosas e é importante na defesa de superfícies?',options:[
    {text:'IgM',value:'a'},
    {text:'IgG',value:'b'},
    {text:'IgA',value:'c'},
    {text:'IgE',value:'d'},
    {text:'IgD',value:'e'}],correct:'c',explanation:'IgA atua em mucosas (secreções) e na imunidade das superfícies mucosas.'},

  {text:'Hipersensibilidade do tipo III está associada a:',options:[
    {text:'Reações imediatas mediadas por IgE',value:'a'},
    {text:'Anticorpos dirigidos a receptores celulares alterando função',value:'b'},
    {text:'Deposição de imunocomplexos solúveis em vasos e tecidos',value:'c'},
    {text:'Citotoxicidade direta por T CD8+',value:'d'},
    {text:'Resposta exclusivamente mediada por complemento sem inflamação',value:'e'}],correct:'c',explanation:'Tipo III = imunocomplexos circulantes depositados que causam vasculite e lesão tecidual.'},

  {text:'O que são reações cruzadas na imunologia?',options:[
    {text:'Quando um anticorpo reconhece apenas um epítopo específico',value:'a'},
    {text:'Quando células T não reconhecem nenhum antígeno',value:'b'},
    {text:'Quando anticorpos dirigidos a um antígeno reagem com antígenos semelhantes em tecido do hospedeiro',value:'c'},
    {text:'Ativação exclusiva do complemento alternativo',value:'d'},
    {text:'Ligação de IgM a MHC',value:'e'}],correct:'c',explanation:'Reação cruzada = anticorpos contra microrganismos que também reagem com antígenos do hospedeiro (ex: febre reumática).'}
];

const pointsPerQuestion = 30 / data.length;
let current = 0, score = 0, userAnswers = [];
const main = document.getElementById('main');
const start = document.getElementById('start');
start.onclick = () => { showQuestion() };

function showQuestion() {
  const q = data[current];
  main.innerHTML = `<div class='question-text'><b>QUESTÃO ${current + 1} (${pointsPerQuestion.toFixed(2)} pts):</b><br>${q.text}</div>
  <div class='options'>${q.options.map((o, i) => `<label><input type='radio' name='opt' value='${String.fromCharCode(97 + i)}'> ${o.text}</label>`).join('')}</div>
  <button id='check'>Verificar</button>
  <div class='feedback' id='fb'></div>`;
  document.getElementById('check').onclick = () => check(q);
}

function check(q) {
  const selected = document.querySelector('input[name=opt]:checked');
  const fb = document.getElementById('fb');
  if (!selected) {
    fb.textContent = 'Selecione uma opção!';
    fb.className = 'feedback incorrect';
    fb.style.display = 'block';
    return;
  }
  const chosen = selected.value;
  const correct = q.correct;
  userAnswers.push({question: q.text, chosen, correct, explanation: q.explanation});
  if (chosen === correct) {
    score += pointsPerQuestion;
    fb.className = 'feedback correct';
    fb.innerHTML = '✅ Correto! ' + q.explanation;
  } else {
    fb.className = 'feedback incorrect';
    fb.innerHTML = '❌ Incorreto. ' + q.explanation;
  }
  fb.style.display = 'block';
  setTimeout(() => {
    current++;
    current < data.length ? showQuestion() : result();
  }, 1300);
}

function result() {
  let html = `<h2 style='text-align:center;color:#117a8b;'>Resultado Final</h2>
  <p style='text-align:center;font-size:1.1rem;'>Sua nota: <b>${score.toFixed(2)} / 30 pontos</b></p>
  <div class='result-list'>`;

  userAnswers.forEach((a, i) => {
    const correctText = a.chosen === a.correct ? "✅ Correto" : "❌ Incorreto";
    const detail = a.chosen === a.correct
      ? `<span style='color:green;'>Você marcou a alternativa correta (${a.correct.toUpperCase()}).</span>`
      : `<span style='color:red;'>Você marcou <b>${a.chosen.toUpperCase()}</b>, o correto era <b>${a.correct.toUpperCase()}</b>.</span>`;
    html += `<div class='result-item'><b>${i + 1}. ${a.question}</b><br>${correctText} — ${detail}<br><em>Explicação:</em> ${a.explanation}</div>`;
  });

  html += `</div><button onclick='location.reload()'>Refazer Avaliação</button>`;
  main.innerHTML = html;
}
</script>
</body>
</html>
