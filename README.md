# Painéis solares

Site para gerir instalações de painéis solares, com três tipos de utilizador. Trabalho da unidade curricular de Programação Web.

## O que faz

- **Cliente:** regista a instalação, descarrega o certificado e vê a produção, os gastos e os créditos de energia.
- **Técnico:** vê as instalações pendentes e envia o certificado que as valida.
- **Gestor de operações:** acompanha as leituras dos clientes com certificado.

As leituras são simuladas por um pequeno servidor à parte (`servermock.js`).

## Tecnologias

Node.js, Express, MongoDB (Mongoose), JWT e bcrypt; HTML, CSS e JavaScript sem bibliotecas.

## Correr

Precisas de Node.js 18 ou mais recente e de um MongoDB local na porta 27017.

1. Instala as dependências na raiz e no `backend`:

   ```bash
   npm install
   cd backend
   npm install
   ```

2. Cria `backend/.env` com um segredo teu:

   ```
   JWT_SECRET=um-texto-longo-e-aleatorio
   ```

3. Arranca os dois servidores a partir de `backend`, cada um no seu terminal:

   ```bash
   node server.js       # porta 3000
   node servermock.js   # porta 3001
   ```

4. Abre `frontend/loginRegisto.html` no navegador.

## Limitações

É um projeto de aprendizagem e não está pronto para uso real. Por exemplo, quem se regista escolhe o seu próprio tipo de utilizador.
