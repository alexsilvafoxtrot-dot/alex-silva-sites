# Alex Silva — Landing Page de Serviços

Página de vendas dos serviços de Alex Silva (visual designer): sites para empresas, páginas de oferta, lojas virtuais e identidade visual. Versão elevada da landing original, mantendo a identidade (fundo `#050816`, ciano `#00E5FF`, verde WhatsApp `#25D366`), os preços e as condições comerciais.

## Como rodar

É HTML, CSS e JavaScript puro, sem etapa de build. Basta servir a pasta:

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

## Estrutura

```
index.html   — página completa (SEO, Open Graph, JSON-LD)
style.css    — design system e responsivo
app.js       — menu mobile, FAQ acessível, reveal on scroll, botão flutuante
assets/      — imagens de prova (Aetheris, ShopNow, Quiosque)
original/    — código original do Alex, preservado como referência
```

## O que a página contém

- **Hero** com chamada principal e CTA direto para o WhatsApp (mensagem pré-preenchida).
- **Serviços**: 4 cards, cada um com link de orçamento específico no WhatsApp.
- **Veja funcionando**: prova real com 3 projetos demonstrativos publicados (Aetheris, ShopNow e Quiosque), com links ao vivo. Sem depoimentos inventados — a seção só entra com depoimentos reais confirmados.
- **Como funciona**: processo em 3 passos.
- **Planos**: Essencial R$ 1.200 · Profissional R$ 2.500 (destaque) · E-commerce R$ 4.500, cada um com CTA próprio. Parcelamento em até 6x no cartão ou Pix com desconto; manutenção a partir de R$ 97/mês.
- **FAQ** acessível (acordeão com `aria-expanded`, operável por teclado).
- **CTA final** e **botão flutuante de WhatsApp** que aparece após a rolagem.

## Decisões técnicas

- **Conversão primeiro**: todo CTA leva ao WhatsApp `5511969695030` com mensagem específica do contexto (serviço ou plano), codificada na URL.
- **Acessibilidade**: skip link, foco visível, contraste AA (texto escuro sobre o verde do WhatsApp e sobre o ciano), `prefers-reduced-motion` respeitado, menu e FAQ operáveis por teclado.
- **SEO local honesto**: meta description e JSON-LD (`ProfessionalService`) citam Pitangui - MG e atendimento online para todo o Brasil, sem endereço inventado.
- **Performance**: sem frameworks; imagens de prova em JPG com `loading="lazy"`; fontes com fallback de sistema.
- **Responsivo**: layout fluido, menu hambúrguer no mobile e alvos de toque confortáveis.

## Testes

Testado com Playwright (Chromium) em 1440×900 e 390×844: links `wa.me` conferidos um a um, FAQ abrindo/fechando por teclado, imagens carregando, sem rolagem horizontal e zero erros de console.
