# ⚡ EvoluçãoFit Pro

Aplicativo de treino focado em **perda de peso e recomposição corporal**, com sobrecarga progressiva automática, cronômetro de descanso, cardio e histórico de evolução.

> *"O mais importante é cuidar de você em primeiro lugar."*

🔗 **Acesse o app:** [https://varsantos.github.io/evolucaofit/](https://varsantos.github.io/App_de_treinos_evolution_pro/)

---

## 📱 Como instalar no celular

Não precisa de loja de aplicativos. Abra o link acima e:

**iPhone (Safari)**
1. Toque em **Compartilhar** (o quadrado com a seta para cima).
2. Escolha **Adicionar à Tela de Início**.

**Android (Chrome)**
1. Toque no menu **⋮**.
2. Escolha **Adicionar à tela inicial** ou **Instalar app**.

O ícone com o raio verde aparece na tela do celular e o app abre em tela cheia, como um aplicativo normal.

> 💡 No iPhone, use sempre pelo ícone da tela de início. Pelo Safari comum, o iOS pode apagar os dados se o site ficar alguns dias sem ser aberto.

---

## ✨ Funcionalidades

### 🏋️ Treinar Agora
- Até **6 treinos** (A a F), cada um com foco e dias da semana próprios
- Selo **HOJE** no treino programado para o dia
- Ajuste de carga (−/+ 2,5 kg) que **salva automaticamente** para os próximos treinos
- Registro do esforço percebido: **Leve**, **Ideal** ou **Falha**
- Sessões de **cardio** com tempo (minutos) e nível de esforço (RPE)
- **Cronômetro de descanso** de 60 s, que inicia sozinho ao marcar um exercício como feito (pausar, +15 s, reiniciar, pular)
- Barra de progresso do treino

### 🧠 Sobrecarga progressiva automática
Sugestões baseadas nas diretrizes do ACSM e nos estudos de Brad Schoenfeld:
- **Subir carga** (+2,5 kg a +5%) após 2 sessões consolidadas ou esforço leve
- **Manter carga** enquanto a progressão não está consolidada
- **Deload** (−10%) quando há falha frequente (fadiga acumulada)
- No cardio, sugere **+5 min** ou aumento de intensidade

### 📝 Configurar Ficha
- Criar, renomear e excluir treinos
- 10 grupos musculares + cardio, com **6 sugestões de exercícios** para cada grupo
- Editar qualquer exercício sem precisar excluir
- Reordenar exercícios (↑ ↓)

### 📊 Histórico & Evolução
- **Calendário mensal** com marcação colorida de cada treino
- Métricas: dias treinados no mês, sequência, minutos de cardio e total de treinos
- **Gráfico de evolução** do volume (kg) por treino
- Toque em um dia para **comparar com o treino anterior** do mesmo tipo
- Resumo ao finalizar o treino: Treino A vs. A anterior, B vs. B, e assim por diante

### 💾 Backup
- **Exportar** a ficha e o histórico em arquivo `.json`
- **Copiar** o JSON para mandar pelo WhatsApp
- **Importar** de outro aparelho, mesclando ou substituindo os dados

---

## 🔒 Onde ficam os dados

Todos os dados ficam salvos **somente no aparelho**, no armazenamento local do navegador. Não existe servidor, login nem envio de dados para a internet.

Isso significa que:
- Cada pessoa tem a sua própria ficha e o seu próprio histórico.
- Se você apagar o app, limpar os dados do navegador ou trocar de celular, os dados se perdem.
- **Faça backups periódicos** em *Configurar Ficha → Exportar Backup (JSON)*.

---

## 🛠️ Tecnologias

- HTML, CSS e JavaScript puro, em um único arquivo
- [Tailwind CSS](https://tailwindcss.com/), compilado localmente para funcionar sem internet
- Gráficos em SVG desenhados pelo próprio código
- `localStorage` para salvar os dados
- [Capacitor](https://capacitorjs.com/) para gerar a versão Android (APK)

### Estrutura

```
index.html      → o aplicativo completo (telas, lógica e animação de abertura)
tailwind.css    → estilos visuais
manifest.json   → configuração para instalar na tela inicial
icon.svg        → ícone do app
```

---

## 🤖 Gerando o APK para Android (opcional)

Requisitos: [Node.js](https://nodejs.org/) (versão LTS) e [Android Studio](https://developer.android.com/studio).

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

No Android Studio: **Build → Generate App Bundles or APKs → Build APK(s)**.

O arquivo é gerado em `android/app/build/outputs/apk/debug/app-debug.apk`.

---

## 👤 Autor

Desenvolvido por **Vagner**, com o apoio de ferramentas de IA.
