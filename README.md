# SlideVoxit — Controle de Slides por Voz

Apresente com a sua voz. Sem cliques, sem controle remoto.

---

## Como usar

1. Abra o PowerPoint e inicie sua apresentação
2. Execute o SlideVoxit
3. Clique em **▶ Iniciar Escuta**
4. Fale a **palavra de ativação** (padrão: *"agora"*)
5. Fale um dos comandos abaixo dentro da janela de 8 segundos

### Comandos de voz (padrão)

| Fale | Ação |
|------|------|
| *"agora"* | Ativa o modo de escuta |
| *"prossiga"* | Avança para o próximo slide |
| *"volte"* | Volta para o slide imediatamente anterior |
| *"retorne"* | Volta ao slide onde estava antes de pular por título |
| *"pause"* | Pausa a apresentação (tela preta) |
| *"continue"* | Retoma a apresentação após pausa |
| *"encerre"* | Encerra a apresentação |
| *"[apelido do slide]"* | Vai diretamente para o slide com aquele apelido |

> Todos os comandos podem ser personalizados na aba **Comandos**.

---

## Recomendação de microfone

Para melhor reconhecimento de voz durante apresentações, recomendamos o uso de um **microfone de lapela** (lavalier). Ele captura sua voz com muito mais clareza do que o microfone embutido do computador, especialmente em ambientes com ruído de fundo ou quando você está se movendo pelo palco.

Modelos acessíveis como **Boya BY-M1** ou **Rode SmartLav+** funcionam muito bem com o SlideVoxit.

---

## Navegação por título

Na aba **Slides**, associe um apelido de voz a cada slide da sua apresentação.

**Exemplo:**
- Slide 3 → *"resultados financeiros"*
- Slide 15 → *"engasgo"*
- Slide 22 → *"conclusão"*

Durante a apresentação diga *"agora"* e depois o apelido para ir diretamente àquele slide.

Os apelidos são salvos **por apresentação** — o mesmo slide pode ter apelidos diferentes em apresentações diferentes. Na próxima vez que abrir a mesma apresentação, os apelidos são carregados automaticamente.

### Retorno após salto

Quando você pula para um slide por título e quer voltar ao ponto onde estava, use *"retorne"*. Ele te leva de volta ao slide exato onde estava antes do salto — não ao slide imediatamente anterior.

---

## Configurações personalizáveis

| Configuração | Descrição | Padrão |
|---|---|---|
| Palavra de ativação | A palavra que liga o modo de escuta | *agora* |
| Avançar slide | Vai para o próximo slide | *prossiga* |
| Voltar slide | Volta para o slide anterior | *volte* |
| Retornar ao pré-salto | Volta ao slide antes do salto por título | *retorne* |
| Pausar | Pausa a apresentação | *pause* |
| Retomar | Retoma após pausa | *continue* |
| Encerrar | Encerra a apresentação | *encerre* |
| Sensibilidade | Tolerância a variações de pronúncia | 70% |
| Janela de comandos | Segundos ouvindo após ativação | 8s |

### Restaurar Padrões

Na aba **Comandos** há um botão **↺ Restaurar Padrões** que volta todos os comandos para os valores originais com um clique.

---

## Primeira execução

Na primeira vez que abrir o SlideVoxit, um assistente de configuração abrirá automaticamente para baixar o modelo de reconhecimento de voz. Escolha o idioma desejado (Português, Inglês ou ambos) e aguarde o download — tudo é feito automaticamente, sem configuração manual.

---

## Histórico de navegação

Na aba **Controle**, o SlideVoxit exibe os últimos slides visitados durante a apresentação, permitindo acompanhar o caminho percorrido.

---

## Instalação (desenvolvimento)

```bash
pip install customtkinter vosk sounddevice rapidfuzz pywin32
python main.py
```

## Gerar .exe

```bash
pip install pyinstaller
py -3.11 -m PyInstaller --noconfirm build.spec
```

---

## Publicação na Microsoft Store

1. Gere o `.exe` com PyInstaller
2. Crie o pacote MSIX com `makeappx`
3. Assine com `signtool`
4. Envie via **Partner Center**: https://partner.microsoft.com

---

## Estrutura do projeto

```
slideflow/
├── main.py              # Interface principal (SlideVoxit)
├── voice_engine.py      # Motor de voz (Vosk)
├── pptx_controller.py   # Controle do PowerPoint
├── overlay.py           # Indicador flutuante
├── config.py            # Configurações
├── setup_wizard.py      # Assistente de primeira execução
├── build.spec           # Script PyInstaller
└── README.md            # Este manual
```
