# Leve — seu objetivo no seu ritmo

App web instalável (PWA) de alimentação e hábitos para **todos os objetivos** (emagrecer, manter, ganhar peso, ganhar massa muscular), com filtros vegetariano, vegano, sem lactose e sem glúten, cerca de 80 opções de refeição e substituições para o que a pessoa tem em casa. Inclui: página de apresentação, rotina diária de hábitos, desafios, movimento (atividades, passos e meta de 150 min/semana), controle de água, cardápios e 13 receitas brasileiras, planejador da semana com lista de compras automática, diário alimentar, SOS da vontade, peso e medidas com gráfico, conquistas, dicas, quiz e modo família (vários perfis no mesmo aparelho).

Site estático, sem build e sem dependências: HTML, CSS e JavaScript puro. Os dados de cada pessoa ficam salvos só no próprio aparelho (localStorage, chave `leve.v1`). Nada é enviado a servidores.

### Backup
Em **Perfil → Seus dados** a pessoa salva um arquivo `leve-backup-AAAA-MM-DD.json` (no celular abre o menu de compartilhar: Arquivos, Drive, WhatsApp) e restaura em outro aparelho, inclusive direto na tela de boas-vindas. O app lembra de fazer backup a cada 14 dias e pede armazenamento persistente ao navegador.

## Tratamento com GLP-1

Para quem usa tirzepatida, semaglutida ou liraglutida prescritas: próxima dose e lembretes, registro com rodízio de local (mapa do corpo), nível estimado no corpo (modelo farmacocinético simplificado), adesão, calculadora de volume para frasco e seringa U-100 (só converte a dose prescrita), sintomas com padrão por dia após a aplicação, suplementos e remédios com lembrete e relatório em PDF para a consulta. O app não indica doses e não tem vínculo com fabricantes.

## Lembretes e alarmes

Na aba Rotina (e nas configurações) há uma tela de lembretes: água em intervalos, café da manhã, fruta, almoço, lanche, jantar, treino, hora de dormir e pesagem, com horário e dias da semana. O botão "Adicionar alarmes ao celular" gera um arquivo de agenda (.ics) com eventos repetidos e alarme no horário, que tocam mesmo com o app fechado, sem servidor. No Android há também links para criar cada lembrete no Google Agenda. Com o app aberto ou em segundo plano, os mesmos horários geram notificações do próprio app.

## Academia

Área de musculação em `#academia` (entrada pela aba Rotina). O usuário escolhe os dias (2 a 6), o nível e o cardio preferido, e o app monta a divisão da semana com séries, repetições, descanso e minutos de cardio de acordo com o objetivo. São 28 exercícios com boneco musculoso em 3D (three.js, empacotado em `g3d.js` e carregado só quando a área aparece), com os músculos trabalhados em destaque. Sem WebGL, o app usa o desenho 2D em canvas.

Exercícios também podem usar ilustração própria em duas posições: arquivos `ex/<id>-a.webp` (início) e `ex/<id>-b.webp` (fim), com `img:'<id>'` no exercício. O app alterna as duas com transição suave, como um GIF. O modo treino tem aquecimento, registro de carga por série, cronômetro de descanso com som e cardio final, e salva a sessão em Movimento como Musculação.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app completo |
| `manifest.webmanifest` | Nome, cores e ícones do app instalado |
| `sw.js` | Service worker: funcionamento offline e notificações |
| `*.png` | Ícones (Android, iPhone, favicon) e `og.png` (prévia ao compartilhar o link) |
| `vercel.json` | Cabeçalhos certos para o service worker e o manifest |

## Publicar na Vercel

1. Suba esta pasta para um repositório no GitHub.
2. Na Vercel: **Add New → Project → Import** o repositório.
3. Framework preset: **Other**. Build command e output directory: deixe em branco.
4. **Deploy**. Cada `git push` publica uma nova versão automaticamente.

## Atualizar o app

Ao mudar arquivos, troque a versão em `sw.js` (`const CACHE = 'leve-v2'` → `'leve-v3'`) para que os celulares com o app instalado baixem a nova versão.

## Rodar localmente

```bash
python3 -m http.server 8080
# abra http://localhost:8080
```

> Os números do app (calorias, IMC, água) são estimativas educativas e não substituem orientação de médico ou nutricionista.

## Estatísticas de acesso

O site carrega o Vercel Web Analytics (`/_vercel/insights/script.js`), que conta visitas de forma anônima, sem cookies e sem nomes. Para ver os números, ative em **Vercel → projeto → Analytics → Enable**.
