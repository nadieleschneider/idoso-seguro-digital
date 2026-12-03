# Idoso Seguro Digital
Protótipo de um guia de proteção contra golpes digitais para pessoas idosas.

Funcionalidades Consulta de golpes com busca por nome e filtro por categoria. Quiz interativo com uma pergunta por vez, feedback imediato e revisão final. Orientações sobre canais oficiais para procurar ajuda. Conteúdo local em arquivos JSON; respostas do quiz não são armazenadas. Interface com fontes maiores, botões ampliados e cores de alto contraste. Como executar Instale o Python 3.10 ou superior.

Abra o terminal do VS Code na pasta do projeto.

Confira a versão do Python:

python --version Se necessário, instale o Streamlit no mesmo Python:

python -m pip install streamlit Inicie a aplicação:

streamlit run app.py Se o comando streamlit não for reconhecido, use:

python -m streamlit run app.py Abra o endereço http://localhost:8501 no navegador. Mantenha o terminal aberto enquanto estiver usando a aplicação. Para encerrar, pressione Ctrl+C no terminal.

melhorar esse readme?

Arquivos anexados: image.png

Com certeza! O seu texto atual já está bem claro e direto, mas dá para dar uma "roupagem" mais profissional (com emojis, seções bem definidas e badges) para o seu perfil no GitHub brilhar mais.

Já que você tem o arquivo requirements.txt ali no repositório, também dá para simplificar as instruções de instalação.

Aqui está uma versão otimizada e pronta para você copiar e colar no seu README.md:

# 🛡️ Idoso Seguro Digital

Protótipo de um guia interativo de proteção contra golpes digitais, desenvolvido com foco na acessibilidade e usabilidade para o público idoso.

---

## 🚀 Funcionalidades

- **Consulta de Golpes:** Busca por nome e filtro por categoria de golpes digitais.
- **Quiz Interativo:** Perguntas dinâmicas (uma por vez) com feedback imediato e revisão final de desempenho.
- **Canais de Ajuda:** Orientações claras sobre órgãos e canais oficiais para denúncias e suporte.
- **Privacidade e Simplicidade:** Conteúdo estruturado em arquivos locais (`JSON`) sem armazenamento de dados de usuários.
- **Acessibilidade (UI):** Interface desenvolvida com fontes ampliadas, botões grandes e esquema de cores em alto contraste.

---

## 🛠️ Tecnologias Utilizadas

- **Python** (Lógica da aplicação)
- **Streamlit** (Interface web interativa)
- **JSON** (Base de dados local)

---

## 📥 Como Executar o Projeto

Certifique-se de ter o **Python 3.10** ou superior instalado em sua máquina.

1. Clone este repositório ou baixe os arquivos.
2. Abra o terminal na pasta raiz do projeto.
3. Instale as dependências listadas no arquivo `requirements.txt`:
   ```bash
   pip install -r requirements.txt
Inicie a aplicação com o Streamlit:
streamlit run app.py
Abra o link gerado no terminal (geralmente http://localhost:8501) no seu navegador.
(Para encerrar a execução, volte ao terminal e pressione Ctrl + C).
