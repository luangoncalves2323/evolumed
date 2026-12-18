# 🗺️ ROADMAP — EvoluMed

> Sistema de fotos de evolução de pacientes para clínicas de estética e saúde.
> Nasceu na Clínica Homenz Hortolândia, onde é usado no dia a dia: 231 pacientes e mais de 3.000 fotos.

**Legenda:** ✅ pronto · 🚧 em andamento · 📅 planejado · 💡 ideia

**Links:**
- 📱 App para testar: https://evolumed-demo.vercel.app (conta de teste: teste@evolumed.com.br · senha evolumed2026)
- 🌐 Site: https://glowframe-patient-stories.lovable.app
- 🎬 Vídeo de apresentação: https://youtu.be/huUkCMRE8YE

---

## Problema que o EvoluMed resolve

Hoje a profissional tira a foto em sala, manda no WhatsApp da clínica, baixa no computador, move para a pasta do paciente e renomeia com a sessão. São uns 6 minutos por paciente. Com cerca de 10 pacientes por dia, as fotos se perdem, ficam sem nome ou atrasadas, e ninguém consegue mostrar a evolução para o paciente na hora. Com o EvoluMed, qualquer antes e depois aparece em menos de 30 segundos.

---

## ✅ Fase 1 — MVP (pronto)

- ✅ Cadastro de pacientes, com as fotos organizadas por sessão (1ª, 2ª, 3ª…)
- ✅ Linha do tempo em ordem crescente, da 1ª sessão até a última
- ✅ Fotos por ângulo: topo, coroa e laterais no capilar (sem foto de frente); frente e outros ângulos no facial e no corporal
- ✅ Comparação antes e depois **lado a lado** e com **cortina** (arrastar para ver a diferença), em pé ou deitada
- ✅ Ajuste de enquadramento com zoom, para alinhar as fotos
- ✅ Descrição de cada sessão
- ✅ Filtro por área: capilar, facial e corporal
- ✅ Envio de várias fotos de uma vez, com data lida do nome do arquivo
- ✅ Logo e identidade visual do EvoluMed
- ✅ Site de apresentação do produto (Lovable)

## ✅ Fase 2 — Clínica real (pronto, com uma importação em andamento)

- ✅ Importar as fotos antigas das pastas da clínica (OneDrive): todas as pastas de pacientes importadas
- 🚧 Importar fotos do grupo "FOTOS" do WhatsApp: primeiras sessões importadas, o restante em andamento
- 📅 Importar as pastas "Fotos <mês>", "ANTES E DEPOIS" e "Nova pasta" (fotos sem nome de paciente)
- ✅ Aviso de **foto repetida** quando a mesma foto é enviada duas vezes (assinatura visual da foto)
- ✅ Kit e tratamento de cada sessão puxados do sistema de estoque
- ✅ Ficha do paciente com resumo: sessões feitas e restantes do pacote
- ✅ Lista de sessões **sem foto**, para ninguém esquecer
- ✅ Estrela nas melhores evoluções (para usar em postagens)
- ✅ **Observação no paciente** (ex.: "Não autorizou o uso de imagem"), com ⚠ na lista
- ✅ **Paciente bloqueado com senha**, para quem não autorizou o uso de imagem
- ✅ Vídeo de apresentação do sistema (no site e no YouTube)

## 🚧 Fase 3 — Produto para outras clínicas (em andamento)

- ✅ **App publicado na Vercel**, aberto para qualquer pessoa testar
- ✅ **Login** com "Criar conta" e "Entrar" (versão de demonstração: a conta e as fotos ficam no navegador de quem usa)
- ✅ **Conta de teste** com 4 pacientes reais que autorizaram o uso de imagem (nada do que é mexido fica salvo)
- ✅ **Teste grátis** com até 15 pacientes
- ✅ **Outras áreas além do capilar:** no cadastro, a clínica escolhe capilar, odonto, facial, barba ou depilação, e o ícone do EvoluMed muda conforme a área
- ✅ **Fotos de teste** com um clique ("Importar fotos de teste"): paciente fictício, feito com IA, para ver a importação funcionando
- ✅ Site de vendas e app ligados: o site leva para o app e o app volta para os planos
- 📅 Fotos guardadas na **nuvem com segurança** (Supabase, com criptografia e backup), para entrar de qualquer celular ou computador
- 📅 Login por profissional, com permissões diferentes (quem só vê e quem pode editar)
- 📅 **LGPD:** termo de consentimento do paciente, controle de quem vê cada foto e exclusão a pedido
- 📅 Aplicativo de celular para tirar a foto direto no sistema
- 📅 Planos de assinatura (por clínica ou por número de pacientes)

## 💡 Fase 4 — Diferenciais

- ✅ **Imagem pronta para o Instagram** com o antes e depois, a logo da clínica e o aviso "Publicação autorizada pelo paciente" (botão "Gerar imagem do post")
- ✅ **Alinhamento automático** de topo e coroa: o sistema acha a cabeça em cada foto e iguala tamanho e posição
- 💡 **Guia de enquadramento** na câmera (silhueta na tela para a foto sair sempre no mesmo ângulo)
- 💡 **Lembrete** quando a sessão foi lançada e a foto não foi tirada
- 💡 **Portal do paciente:** o paciente recebe um link, entra com o CPF e um código de acesso e vê a própria evolução, só para leitura e com registro de acesso (LGPD)
- 💡 Relatório de evolução em PDF para enviar ao paciente
- 💡 Igualar luz e cor das fotos automaticamente
- 💡 Integração com sistemas de agenda e CRM das clínicas

---

## Próximos marcos

| Marco | O que entrega |
|---|---|
| 1 | Todas as fotos antigas da Homenz Hortolândia dentro do sistema (pastas ✅ · WhatsApp 🚧) |
| 2 | Clínica usando no dia a dia, sem WhatsApp no meio |
| 3 | Nuvem segura (Supabase), login por profissional e LGPD prontos |
| 4 | Primeira clínica fora da Homenz usando o EvoluMed |

---

*Equipe: Luan e sócio (Homenz Hortolândia) · Projeto do curso de IA · Feito com Claude, Lovable, ElevenLabs e Suno · Mais de 100 versões em duas semanas · Atualizado em 17/12/2026*
