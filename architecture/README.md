# Architecture

Overview of how summa-ai will work: an assistant that answers in Portuguese with citations from the works of Saint Thomas Aquinas and, later, Saint Augustine. The product scope is in the [`README.md`](../README.md). The project is in the planning phase: anything not yet decided is marked as "to be defined".

## Application

![Application architecture](application.svg)

The app (Expo and React Native) sends the question to the API (Fastify). The API generates the question's embedding, searches PostgreSQL with pgvector for the closest passages and sends the question, along with those passages, to the language model. The answer comes back in Portuguese, citing the passage by work, question and article (Thomas) or by book and chapter (Augustine), with the Latin next to the translation. Outside the question path, ingestion prepares the public-domain corpus and stores the passages and embeddings in the database. The embedding and model providers have not been chosen yet; the proposal is to start with a cheaper model and invest in the quality of the corpus.

## Infrastructure and deploy

![Corpus ingestion and deploy](infrastructure.svg)

Corpus preparation runs offline: the free sources are cleaned and split by article or chapter, each passage becomes an embedding, and everything is stored in PostgreSQL with pgvector. Only public-domain texts come in, such as the Latin of old editions and the English translation by the Dominican Fathers (1911–1925); the known Portuguese translations of the Summa are still under copyright, and how to handle the translation shown to the user is an open decision. API hosting, the managed database, CI and the app's publication are not defined yet.

## Technologies

![Technologies by layer](stack.svg)
