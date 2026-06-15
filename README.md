# desenvolvendo-interfaces-inclusivas<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Desafio: Controle de Leitura Estável</title>
  
  <style>
    /* ==============================================
       1. RESET UNIVERSAL E BOX-SIZING
       ============================================== */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', system-ui, sans-serif;
      background-color: #0f172a;
      color: #f8fafc;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
    }

    /* ==============================================
       2. CARD PRINCIPAL
       ============================================== */
    .container {
      background-color: #1e293b;
      width: 100%;
      max-width: 450px;
      padding: 30px;
      border-radius: 12px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
      text-align: center;
    }

    h1 {
      font-size: 22px;
      margin-bottom: 10px;
      color: #38bdf8;
    }

    p {
      color: #94a3b8;
      font-size: 14px;
      margin-bottom: 25px;
    }

    /* ==============================================
       3. ÁREA DE EXIBIÇÃO DA LEITURA
       ============================================== */
    .tela-leitura {
      background-color: #0f172a;
      border: 2px solid #334155;
      border-radius: 8px;
      padding: 20px;
      min-height: 120px;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 16px;
      margin-bottom: 25px;
      transition: all 0.3s ease;
    }

    /* Estado visual quando estiver carregando */
    .tela-leitura.carregando {
      border-color: #eab308;
      color: #eab308;
      font-style: italic;
    }

    /* ==============================================
       4. BOTÃO INTERATIVO E PSEUDOCLASSES
       ============================================== */
    .btn-ler {
      width: 100%;
      background-color: #38bdf8;
      color: #0f172a;
      border: none;
      padding: 14px;
      font-size: 16px;
      font-weight: 700;
      border-radius: 6px;
      cursor: pointer;
      transition: all 0.2s ease;
      outline: none;
    }

    /* [ :HOVER ] */
    .btn-ler:hover {
      background-color: #0ea5e9;
    }

    /* [ :FOCUS ] */
    .btn-ler:focus {
      box-shadow: 0 0 0 4px rgba(56, 189, 248, 0.4);
    }

    /* [ :ACTIVE ] */
    .btn-ler:active {
      transform: scale(0.98);
    }

    /* ESTADO DESABILITADO (Trava de segurança no CSS) */
    .btn-ler:disabled {
      background-color: #334155;
      color: #64748b;
      cursor: not-allowed;
      transform: none;
    }
  </style>
</head>
<body>

  <main class="container">
    <h1>Simulador de Leitura Estável</h1>
    <p>Clique no botão abaixo para iniciar a leitura. Teste cliques rápidos e repetidos para ver a trava em ação!</p>
    
    <div id="tela" class="tela-leitura">Aguardando comando de leitura...</div>
    
    <button id="btnIniciar" class="btn-ler">Iniciar Leitura</button>
  </main>

  <script>
    const btnIniciar = document.getElementById('btnIniciar');
    const tela = document.getElementById('tela');
    
    // Variável para guardar o identificador do timer atual
    let timerLeitura = null;

    // Lista de frases simuladas para a leitura
    const dadosSimulados = [
      "Leitura concluída com sucesso! [Log: Bloco 01 OK]",
      "Novos dados processados corretamente! [Log: Bloco 02 OK]",
      "Sincronização finalizada sem erros. [Log: Bloco 03 OK]"
    ];

    function executarLeitura() {
      // 1. GARANTIA: Se já houver um timer rodando, cancela o anterior
      if (timerLeitura !== null) {
        clearTimeout(timerLeitura);
      }

      // 2. IMPEDIR MULTIPLAS LEITURAS: Desabilita o botão para evitar cliques simultâneos
      btnIniciar.disabled = true;
      
      // Ajusta o visual da tela para o estado de carregamento
      tela.classList.add('carregando');
      tela.innerText = "Executando leitura (Aguarde 2 segundos)...";

      // Simula o tempo de resposta de uma leitura real (2 segundos)
      timerLeitura = setTimeout(() => {
        
        // Escolhe uma frase aleatória da nossa lista
        const fraseAleatoria = dadosSimulados[Math.floor(Math.random() * dadosSimulados.length)];
        
        // 3. SUBSTITUIÇÃO: Insere o novo conteúdo limpando o aviso anterior
        tela.classList.remove('carregando');
        tela.innerText = fraseAleatoria;
        
        // 4. LIBERAÇÃO: Reativa o botão para uma próxima leitura estável
        btnIniciar.disabled = false;
        timerLeitura = null; // Reseta o controle do timer
        
      }, 2000);
    }

    // Ouvinte de evento para capturar o clique do usuário
    btnIniciar.addEventListener('click', executarLeitura);
  </script>

</body>
</html>
