# Boas práticas de Git e GitHub

1. Use commits pequenos e significativos
   - Faça commits frequentes com mudanças bem delimitadas.
   - Escreva mensagens claras e descritivas, explicando o porquê da alteração.

2. Trabalhe sempre em branches
   - Crie branches para cada nova feature, correção ou experimento.
   - Mantenha a branch `main` ou `master` estável e só faça merge quando estiver pronta.

3. Faça pull antes de push
   - Sincronize seu repositório local com o remoto antes de enviar alterações.
   - Resolva conflitos de merge localmente para evitar problemas no histórico.

4. Use `.gitignore` corretamente
   - Ignore arquivos gerados automaticamente, binários e dados sensíveis.
   - Isso mantém o repositório limpo e evita o envio acidental de arquivos desnecessários.

5. Documente e comente pull requests
   - Explique o objetivo das mudanças no PR e destaque pontos importantes.
   - Peça revisão de colegas e responda ao feedback de forma colaborativa.
