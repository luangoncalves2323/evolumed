# 🗺️ ROADMAP — Estoque Homenz Hortolândia

> Sistema de controle de estoque e sessões da Clínica Homenz Hortolândia.
> Integra com o **EvoluMed**, que é o sistema de fotos de evolução, e no futuro com a agenda **UNO (Unobject)**.

**Legenda:** ✅ pronto · 🚧 em andamento · 📅 planejado · 💡 ideia

---

## O problema que ele resolve

Cada sessão gasta materiais diferentes, e sem controle a clínica não sabe:
- quanto tem de cada produto;
- quando precisa comprar;
- quantas sessões cada paciente ainda tem no pacote.

O sistema dá baixa no estoque automaticamente a cada sessão lançada, usando kits prontos.

---

## ✅ Fase 1 — Base (pronto)

- ✅ **Cadastro de materiais** com entradas e saídas
- ✅ **Kits por tratamento**:
  - Capilar: ativos Kit 1, Kit 2 e Kit 3
  - Descartáveis: Kit IMP e Kit MMP
  - Corporal: Kit Intradérmico e Kit Intramuscular
- ✅ **Lançamento de sessão com baixa automática** dos materiais do kit
- ✅ **Kit capilar escolhido pelo número da sessão**:
  - Kit 1 nas sessões 1, 3, 5, 7, 9 e 11
  - Kit 2 nas sessões 2, 4, 8 e 10
  - Kit 3 nas sessões 6 e 12
- ✅ **Pacotes de pacientes**, com sessões feitas e sessões restantes
- ✅ **Registro de quem lançou** cada entrada, saída e sessão (Dra. Pâmella, Dra. Érica, Gabriella e Patrick)

## 🚧 Fase 2 — Acompanhamento de pacientes (em andamento)

- 🚧 **Pacientes sumidos:** lista de quem ainda tem sessão no pacote e não vem há mais de 4 semanas, para a recepção chamar de volta
- 📅 **Cruzar com o CRM:** quem fechou no UNO comparado com as sessões lançadas no estoque
- 📅 **Integração com o EvoluMed:**
  - o kit de cada sessão aparece como legenda nas fotos de evolução
  - a ficha do paciente mostra as sessões que ainda não têm foto

## 📅 Fase 3 — Integração com a agenda

- 📅 **Integrar com o UNO (Unobject):** pacientes e sessões realizadas atualizados sozinhos, sem lançar duas vezes
- 📅 **Sessão agendada que vira sessão realizada** com um clique, já dando baixa no estoque
- 📅 **Faltas e remarcações** contadas no histórico do paciente

## 💡 Fase 4 — Gestão inteligente (futuro)

- 💡 **Alerta de estoque mínimo** antes do produto acabar
- 💡 **Previsão de compra** com base nas sessões agendadas das próximas semanas
- 💡 **Controle de validade e lote** dos ativos
- 💡 **Custo por sessão e por tratamento**, para saber a margem real de cada pacote
- 💡 **Relatório mensal:** consumo, compras, sessões feitas e pacientes ativos
- 💡 **Lembrete ao paciente** pelo WhatsApp quando estiver sem vir há semanas

---

## Próximos marcos

| Marco | O que entrega |
|---|---|
| 1 | Lista de pacientes sumidos funcionando na recepção |
| 2 | Estoque e EvoluMed conversando (kit e sessões sem foto) |
| 3 | Agenda UNO integrada, sem lançamento duplicado |
| 4 | Alertas de estoque mínimo e custo por sessão |

---

*Clínica Homenz Hortolândia · Atualizado em 10/12/2026*
