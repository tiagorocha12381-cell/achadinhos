# ACHADINHOS — pacote de publicação

Este pacote contém a versão inicial funcional da loja web ACHADINHOS, conectada ao projeto Supabase informado.

## Arquivos
- `index.html`: loja responsiva, catálogo, busca, categorias, favoritos, autenticação e painel administrativo.
- `.github/workflows/pages.yml`: publicação automática no GitHub Pages.

## Publicar no GitHub pelo celular
1. Extraia este ZIP no celular.
2. Abra o repositório `https://github.com/tiagorocha12381-cell/achadinhos`.
3. Toque em **Add file → Upload files**.
4. Envie `index.html` e a pasta `.github` (com `workflows/pages.yml`) para a raiz do repositório.
5. Faça o commit na branch `main`.
6. Em **Settings → Pages**, selecione **GitHub Actions** como fonte, se ainda não estiver selecionado.
7. Aguarde o workflow terminar em **Actions**.

O endereço esperado do site será:
`https://tiagorocha12381-cell.github.io/achadinhos/`

## Configuração obrigatória do Supabase Auth
No painel do projeto Supabase `yfkkvebqfcnjumroftsi`:
1. Abra **Authentication → URL Configuration**.
2. Defina **Site URL** como `https://tiagorocha12381-cell.github.io/achadinhos/`.
3. Adicione o mesmo endereço em **Redirect URLs**.
4. Salve.

Isso permite que os links de confirmação e recuperação retornem ao site. O envio de e-mails depende da configuração de e-mail do Supabase; não use sua senha do Gmail no código.

## Segurança
- O navegador usa somente a chave publishable, que é apropriada para uso público quando as políticas RLS estão corretamente configuradas.
- Nunca coloque `service_role` ou segredo administrativo no HTML.
- A autorização de administrador é verificada pela tabela `public.store_admins`; não basta o usuário alterar dados do próprio perfil.
- Mantenha RLS habilitado e as políticas de `products`, `store_admins` e `user_favorites` restritas conforme configurado no banco.
- O painel de cadastro/exclusão só funciona para contas listadas em `store_admins`.
- Não coloque dados pessoais, senhas ou tokens privados no repositório.

## Observações
- O catálogo mostra os registros ativos da tabela `public.products`. O pacote não inventa produtos, preços ou links.
- O espaço publicitário é apenas um local reservado. Monetização exige aprovação e código fornecido pela plataforma de anúncios.
- Links de afiliado devem ser seus links válidos e autorizados.
- Confirmação de e-mail depende de Site URL/Redirect URLs e do serviço de e-mail configurado no Supabase.
