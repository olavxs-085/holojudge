# HoloJudge

Juiz digital de **Star Wars: Unlimited** da loja Punch It TCG.

- `/` app dos jogadores (instale no celular: menu do navegador → "Adicionar à tela inicial")
- `/juiz/` painel do organizador

O site só tem a chave **publicável** do Supabase (ela só faz o que as regras de acesso do banco permitem).
Nenhuma chave secreta fica neste repositório: a IA (Gemini, cota gratuita) roda numa Edge Function do Supabase.
