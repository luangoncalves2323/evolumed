# 🗺️ ROADMAP — EvoluMed

> Sistema de fotos de evolução de pacientes para clínicas de estética e saúde.
> Nasceu na Clínica Homenz Hortolândia, onde é usado no dia a dia: 176 pacientes cadastrados e mais de 3.000 fotos (3.056 em 20/12).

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
- ✅ Envio de várias fotos de uma vez: **sessão e data preenchidas sozinhas**, lidas do nome do arquivo ou de dentro da foto (EXIF), mesmo quando o celular renomeia as fotos; dá para mandar várias sessões de uma vez
- ✅ Logo e identidade visual do EvoluMed
- ✅ Site de apresentação do produto (Lovable)

## ✅ Fase 2 — Clínica real (pronto, com uma importação em andamento)

- ✅ Importar as fotos antigas das pastas da clínica (OneDrive): todas as pastas de pacientes importadas
- 🚧 Importar fotos do grupo "FOTOS" do WhatsApp: as sessões novas já entram pelo WhatsApp Web (19/12: 9 pacientes e 49 fotos de uma vez, com paciente novo cadastrado na hora); fotos mais antigas em andamento
- 📅 Importar as pastas "Fotos <mês>", "ANTES E DEPOIS" e "Nova pasta" (fotos sem nome de paciente)
- ✅ Aviso de **foto repetida** quando a mesma foto é enviada duas vezes (assinatura visual da foto)
- ✅ Kit e tratamento de cada sessão puxados do sistema de estoque
- ✅ Ficha do paciente com resumo: sessões feitas e restantes do pacote
- ✅ Lista de sessões **sem foto**, para ninguém esquecer
- ✅ Estrela nas melhores evoluções (para usar em postagens)
- ✅ **Observação no paciente** (ex.: "Não autorizou o uso de imagem"), com ⚠ na lista
- ✅ **Paciente bloqueado com senha**, para quem não autorizou o uso de imagem
- ✅ Vídeo de apresentação do sistema (no site e no YouTube)
- 🚧 Fotos lançadas no **UNO CRM** (aba Clínico › Arquivos): já dá para conferir quais pacientes têm foto lá e não estão no EvoluMed; falta um jeito de baixar, porque o UNO não libera o download

## 🚧 Fase 3 — Produto para outras clínicas (em andamento)

- ✅ **App publicado na Vercel**, aberto para qualquer pessoa testar
- ✅ **Login** com "Criar conta" e "Entrar" (versão de demonstração: a conta e as fotos ficam no navegador de quem usa)
- ✅ **Conta de teste** com 4 pacientes reais que autorizaram o uso de imagem (nada do que é mexido fica salvo)
- ✅ **Teste grátis** com até 15 pacientes
- ✅ **Outras áreas além do capilar:** no cadastro, a clínica escolhe capilar, odonto, facial, barba ou depilação, e o ícone do EvoluMed muda conforme a área
- ✅ **Fotos de teste** para baixar com um clique ("Baixar fotos de teste"): paciente fictício feito com IA, com sessão e data no nome, para testar o envio de fotos
- ✅ Site de vendas e app ligados: o site leva para o app e o app volta para os planos
- 📅 Fotos guardadas na **nuvem com segurança** (Supabase, com criptografia e backup), para entrar de qualquer celular ou computador
- 📅 Login por profissional, com permissões diferentes (quem só vê e quem pode editar)
- 📅 **LGPD:** termo de consentimento do paciente, controle de quem vê cada foto e exclusão a pedido
- 📅 Aplicativo de celular para tirar a foto direto no sistema
- 📅 Planos de assinatura (por clínica ou por número de pacientes)

## 💡 Fase 4 — Diferenciais

- ✅ **Imagem pronta para o Instagram** com o antes e depois, a logo da clínica e o aviso "Publicação autorizada pelo paciente" (botão "Gerar imagem do post")
- ✅ **Alinhamento automático** de topo e coroa: o sistema acha a cabeça em cada foto e alinha o antes e o depois juntos, no mesmo tamanho, sem faixa vazia e sem cortar a cabeça (zoom máximo de 1,4x)
- ✅ App mais leve no celular: o alinhamento não trava mais a tela, a tela inteira ficou mais compacta e "Ajustar tamanho" rola até a foto
- 💡 **Guia de enquadramento** na câmera (silhueta na tela para a foto sair sempre no mesmo ângulo)
- 💡 **Lembrete** quando a sessão foi lançada e a foto não foi tirada
- 💡 **Portal do paciente:** o paciente recebe um link, entra com o CPF e um código de acesso e vê a própria evolução, só para leitura e com registro de acesso (LGPD)
- 💡 **Imagens de post salvas na pasta do paciente:** cada imagem gerada para o Instagram fica guardada numa subpasta "Posts", dentro da pasta do paciente, separada das fotos das sessões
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

*Equipe: Luan e sócio (Homenz Hortolândia) · Projeto do curso de IA · Feito com Claude, Lovable, ElevenLabs e Suno · Mais de 100 versões em duas semanas · Atualizado em 20/12/2026*
