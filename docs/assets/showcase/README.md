# Documentation showcase assets

## ReAct on the project and handbook homepages

The shared images in [the handbook theme](../../theme/assets/showcase/)
show selected excerpts from Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak
Shafran, Karthik Narasimhan and Yuan Cao, *ReAct: Synergizing Reasoning and
Acting in Language Models*, ICLR 2023. The [arXiv v3 paper](https://arxiv.org/abs/2210.03629v3)
is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

- `react-overview.png` shows the title, abstract and outline beside PDF page 1.
- `react-reader.png` shows Figure 1 and its caption beside PDF page 2.
- `react-cross-page.png` shows a continuous Markdown paragraph alongside the
  break between PDF pages 3 and 4.
- `react-results.png` shows the ALFWorld and WebShop results beside Tables 3 and
  4 on PDF page 8.
- `react-citation.png` shows the WebGPT citation preview alongside the original
  passage on PDF page 9.
- `install-route.png` and `first-paper-route.png` illustrate setup.
- `mcp-overview.png` shows the connection between Zotero and an AI agent.

The ReAct images come from five full-screen Zotero captures. The native reader
shows the plugin's extracted content in the left pane and the source PDF in the
right pane. The documentation crop removes the app menu and tab strip while
retaining the reader toolbar, full contents sidebar and both panes. The resulting
2559 × 1259 PNGs retain the original pixels in the cropped area.

## Earlier reader component screenshots

These PNGs demonstrate the current reader components using an original fictional
paper, **Tree cover and urban heat exposure**, with invented authors, references
and table values. No private library records or published paper bodies are used.
The figures illustrate interface behavior and make no scientific or performance
claim. Project-created demonstration text and screenshots use the project MIT license.

- `reader-overview.png`: structured reading and heading navigation.
- `document-search.png`: local full-text search for `tree cover`, showing actual
  matched passages and locations from the synthetic content.
- `block-editing.png`: the actual block editor's Markdown preview, with a
  corrected synthetic paragraph and results table.

The screenshots were captured at 1200 × 760 in headless Chrome using Playwright.
The fixture bundles `src/ui/views/content-reader.ts` and its shipped reader,
search, editor, rendering, Fluent and CSS dependencies. It provides a mock Zotero
host and synthetic attachment content. Native PDF/window chrome and position-sync
controls are omitted because there is no native PDF in this fixture. These are
component demonstrations, not screenshots of a complete Zotero installation or
proof of native runtime/provider acceptance.

When refreshing screenshots, use the current production components and an
isolated synthetic fixture. Exercise the actual search and editor controls before
capturing their states. Preserve the original source-context and draft/save
semantics; never insert private papers, credentials or unaccepted feature mockups.
Update captions in the reader guide if the depicted behavior changes.
