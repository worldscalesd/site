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

* Referência de valores aceitos

Campo       	        Valores permitidos                                                  	Observação
-----------------------------------------------------------------------------------------------------------------------------------------------------------------
variant	               "info", "promo", "warning", "update"	                                    Define ícone e paleta/gradiente padrão ("info" se omitido).
layout	                "compact", "hero"	                                                    Se omitido, vira "hero" quando há backgroundImage, senão "compact".
backgroundImage	        https://... ou ./assets/...(.webp|.png|.jpg|.svg)	                    Se falhar offline, cai para o gradiente do card sem ícone quebrado.
backgroundPosition	    1 ou 2 tokens: center, top, bottom, left, right, 0%–100%	            Ex.: "center 20%", "right top".
overlayOpacity	        0 a 0.85	                                                            Opacidade do véu escuro sobre a imagem (padrão 0.72).
color / background	    Hex #RGB, #RRGGBB ou #RRGGBBAA	                                        background só em badgeStyle. Ignorados no modo alto contraste.
size	                "sm", "md", "lg", "xl"	                                                Escala em rem (respeita tamanho de fonte do app).
weight	                "normal" (400), "semibold" (600), "bold" (700), "extrabold" (800)	    Aceita texto ou número.
font	                "sans", "display", "serif", "mono"	                                    Famílias locais/sistema (funciona 100% offline).
shadow	                "none", "soft", "strong" (ou true/false)	                            Útil para legibilidade sobre imagens claras.
italic / uppercase	    true / false	Opcionais.
ctaAction	            "tab:home|pass|social", 
                        "route:partyGames|soloGames|markers|selectors|settings", 
                        "game:<id>", "modal:club", "https://..."	                            Qualquer outro formato é ignorado por segurança.
minVersion / 
belowVersion	        Semver (ex.: "5.1", "5.2.0")	                                        Exibe se instalada >= minVersion e instalada < belowVersion.
minBuild / belowBuild	Inteiro positivo (versionCode, ex.: 16)	                                Exibe se build >= minBuild e build < belowBuild.