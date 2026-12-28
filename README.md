# Nexvon Fluency — deploy no GitHub Pages + Supabase

Estrutura pronta para subir do zero:

```text
/
├─ index.html                         # Landing + painéis admin, operador e afiliado
├─ .nojekyll                          # Evita processamento do Jekyll
├─ assets/
│  └─ brand.jpg                      # Marca visual usada no topo, rodapé e login
└─ supabase/
   └─ supabase-nexvon-completo.sql   # Tabelas, RPCs, permissões e reset de teste
```

## 1. GitHub Pages

1. Crie um repositório novo no GitHub (pode ser público).
2. Envie todos os arquivos e pastas desta pasta para a raiz do branch `main`.
3. Acesse **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`.
5. Salve e aguarde o deploy. O endereço será `https://<usuario>.github.io/<repositorio>/`.

Não há build, npm, React ou GitHub Actions: o `index.html` é autossuficiente.

## 2. Supabase

1. Crie/abra o projeto em `https://supabase.com/dashboard`.
2. Abra **SQL Editor → New query**.
3. Copie todo o conteúdo de `supabase/supabase-nexvon-completo.sql` e clique em **Run**.
4. Confirme que não houve erro. O arquivo usa `create table if not exists` e não apaga vendas, afiliados, saques, KYC ou configurações existentes.

### Conexão no `index.html`

Procure o bloco:

```js
const SUPABASE_URL='https://wpwmghgwqlrhvqjqfkav.supabase.co';
const SUPABASE_KEY='sb_publishable_jb5IABPi0WR7tYgu9Ico-Q_vFzRzo8Y';
```

Se for usar um projeto novo do Supabase, substitua por:

- `SUPABASE_URL`: **Project URL** em **Project Settings → API**.
- `SUPABASE_KEY`: chave **anon / public / publishable** em **Project Settings → API**.

Não use a chave `service_role` no frontend.

## 3. Testes após o deploy

- Administrador: senha inicial `admin123`.
- Operador: usuário `admin`, senha `admin2100`.
- Afiliado: cadastre uma conta pela área de afiliados ou use um código já existente.

Depois do primeiro acesso admin, troque a senha em **Segurança**.

## 4. Integrações já configuradas

- Checkout InfinitePay: constante `CHECKOUT` no topo do script.
- WhatsApp da equipe: constante `WA_NUMBER=5519997048175`.
- Vídeo de apresentação: iframe do Google Drive.
- Leads/vendas: tabela `sales`.
- Cliques de afiliados: tabela `clicks`.
- KYC, banco, saques, comissões, financeiro e impostos: tabelas/RPCs do SQL.

## 5. Observações

- O SQL cria as permissões públicas necessárias para leads e cliques; os dados sensíveis continuam acessíveis somente pelas RPCs `security definer`.
- Notificações de pagamento são locais no navegador e abrem o WhatsApp com mensagem pronta. Não há webhook próprio sem backend adicional.
- Se o domínio for `nexvonfluency.com.br`, adicione-o em **Authentication → URL Configuration** e ajuste `siteUrl` nas configurações do painel, se necessário.
