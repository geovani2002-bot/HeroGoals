# HERO GOALS — PWA v2 (GitHub Pages)

Pacote atualizado (**v2**) pronto para subir na raiz do seu repositório no GitHub Pages (`HeroGoals`).

## Melhorias incluídas na v2

- **IndexedDB + LocalStorage:** fotos do Diário e Missões salvas com alta capacidade no IndexedDB (sem risco de perda silenciosa ao passar de 5 MB), com alerta de cota caso o dispositivo fique sem espaço.
- **Fuso horário local (Brasília):** substituídos todos os usos de `toISOString()` (UTC) por data local — fim do bug de atraso/XP negativa após as 21h.
- **Confirmação ao excluir:** modal próprio de confirmação antes de apagar Metas, Missões ou páginas do Diário.
- **Sanitização HTML e etiquetas seguras:** escape de texto do usuário em todo o app e filtro de etiquetas imune a aspas/caracteres especiais.
- **Edição de foto em Missões:** exibe status real da foto anexada e permite removê-la.
- **Service Worker `v2`:** limpa automaticamente o cache da v1 ao publicar no GitHub Pages.

## Como atualizar no GitHub

1. Extraia o ZIP e substitua os arquivos na raiz da branch `main` do repositório `HeroGoals` (especialmente `index.html` e `sw.js`).
2. Aguarde ~1 minuto o deploy na aba **Actions**.
3. Feche e abra o app no celular — seus dados já salvos são preservados automaticamente e migrados para o IndexedDB.
