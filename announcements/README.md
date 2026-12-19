* id: identificador único. Se você trocar o id ao publicar um novo aviso, ele aparece novamente mesmo para quem fechou o anterior.

* active: mude para false (ou deixe "announcements": []) para ocultar a área de avisos na Home.

* priority: número inteiro — quando houver mais de um aviso ativo, apenas o de maior prioridade é exibido.

* variant: "info" (azul), "promo" (violeta), "warning" (âmbar) ou "update" (verde).

* title / message / ctaLabel: aceitam objeto por idioma (pt, en, es, uk) ou texto simples. Se faltar algum idioma, o app faz fallback automático para pt → en.

* ctaAction (opcional):

    > Abas: "tab:social", "tab:pass", "tab:home"
    > Telas: "route:partyGames", "route:soloGames", "route:markers", "route:selectors", "route:settings"
    > Jogos: "game:impostor", "game:icebreaker", "game:contact", "game:knowMore", "game:dots", "game:password", "game:dice", "game:timer", "game:picker", "game:score", "game:chips", "game:board"
    > Clube: "modal:club"
    > Link externo: qualquer URL "https://..."

* dismissible: true exibe o botão × para fechar; false mantém o aviso fixo enquanto ativo.

* startsAt / endsAt (opcional): datas ISO em UTC (ex.: "2026-12-25T00:00:00Z") para agendar início e término automáticos.

* Ajustes opcionais:
    > Sem botão de ação: se quiser apenas informar (sem CTA), remova ctaLabel e ctaAction (ou deixe como null).
    > Levar para o Club / pacotes extras: troque "ctaAction" para "modal:club" (ou "tab:pass").
    > Quando a atualização sair: basta trocar o "id" (ex.: "atualizacao-novos-baralhos-2026"), mudar "variant" para "update" e apontar "ctaAction" para "https://play.google.com/store/apps/details?id=br.com.worldscalesd.gameroom" — assim o novo aviso volta a aparecer mesmo para quem fechou o anterior.