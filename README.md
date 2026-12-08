# @ceroan/kizami-typography

## これはなに？

Tailwind CSS v4での利用を前提とした、フォントサイズの拡張ライブラリです。デフォルトのフォントサイズは13サイズ（`text-xs`～`text-9xl`）のところ、より細かく刻んだ20サイズ（`text-5xs`～`text-9xl`）を使えるようになります。あわせて、画面の幅に応じてルートのフォントサイズを調整します。

Tailwind CSSデフォルトのフォントサイズは、サイズの種類がやや足りないと感じていました。本文（`text-base`）より小さい文字は`text-sm`（14px）と`text-xs`（12px）の2つだけで、注記、ラベル、補足などを何段階かに分けたい場面で困ることがあります。

kizami-typographyを読み込むだけで、フォントサイズの種類を拡張できます。kizamiは、日本語の「刻み」に由来します。

## インストール

```sh
pnpm add @ceroan/kizami-typography
```

npmやyarnでも同じようにインストールできます。

## 使い方

Tailwind CSSを読み込んでいる箇所に、次の1行を追加します。

```css
@import "tailwindcss";
@import "@ceroan/kizami-typography";
```

## 機能1：フォントサイズ拡張

使えるクラスと、その値は以下のとおりです。デフォルトの13サイズに新たに7サイズを追加します。

| クラス | 区分 | `font-size` | `line-height` | デフォルトの`font-size` | デフォルトの`line-height` |
|---|---|---|---|---|---|
| `text-5xs` | 追加 | 0.7rem（11.2px） | 1.4 | — | — |
| `text-4xs` | 追加 | 0.75rem（12px） | 1.4 | — | — |
| `text-3xs` | 追加 | 0.81rem（12.96px） | 1.4 | — | — |
| `text-2xs` | 追加 | 0.86rem（13.76px） | 1.4 | — | — |
| `text-xs` | 変更あり | 0.91rem（14.56px） | 1.5 | 0.75rem（12px） | 1.333 |
| `text-sm` | 変更あり | 0.95rem（15.2px） | 1.6 | 0.875rem（14px） | 1.429 |
| `text-base` | 変更あり | 1rem（16px） | 1.6 | 1rem（16px） | 1.5 |
| `text-md` | 追加 | 1rem（16px） | 1.6 | — | — |
| `text-mdlg` | 追加 | 1.04rem（16.64px） | 1.5 | — | — |
| `text-lg` | 変更あり | 1.11rem（17.76px） | 1.3 | 1.125rem（18px） | 1.556 |
| `text-xl` | 変更あり | 1.26rem（20.16px） | 1.3 | 1.25rem（20px） | 1.4 |
| `text-2xl` | 変更あり | 1.5rem（24px） | 1.3 | 1.5rem（24px） | 1.333 |
| `text-2.5xl` | 追加 | 1.65rem（26.4px） | 1.3 | — | — |
| `text-3xl` | 変更あり | 1.875rem（30px） | 1.3 | 1.875rem（30px） | 1.2 |
| `text-4xl` | 変更あり | 2.25rem（36px） | 1.2 | 2.25rem（36px） | 1.111 |
| `text-5xl` | 変更なし | 3rem（48px） | 1 | 3rem（48px） | 1 |
| `text-6xl` | 変更なし | 3.75rem（60px） | 1 | 3.75rem（60px） | 1 |
| `text-7xl` | 変更なし | 4.5rem（72px） | 1 | 4.5rem（72px） | 1 |
| `text-8xl` | 変更なし | 6rem（96px） | 1 | 6rem（96px） | 1 |
| `text-9xl` | 変更なし | 8rem（128px） | 1 | 8rem（128px） | 1 |

- 追加：kizami-typographyが追加したサイズです。
- 変更あり：デフォルトのうち、`font-size`または`line-height`の値を変えたサイズです。
- 変更なし：デフォルトのまま変更はありません。

※pxの値は、ルートのフォントサイズが16pxの場合の換算です。  
※デフォルトの`line-height`は、小数点第3位までに丸めた値です。

あわせてデフォルトの8サイズ（`text-xs`～`text-4xl`）の値を変更しています。すでにデフォルトのクラスを使っているプロジェクトに導入すると、文字の大きさや行間が変わりますのでご注意ください。

### 値を変える

一部の値を変えるときは、`@theme`で上書きします。

```css
@import "tailwindcss";
@import "@ceroan/kizami-typography";

@theme {
	--text-base--line-height: 1.5;
}
```

※`text-2.5xl`の変数名は、ピリオドをエスケープして`--text-2\.5xl`と書きます。

### 使っていない変数も出力する

何も指定しなければ、Tailwind CSSが使用を検出した変数だけがCSSに出力されます。別途処理されるVueの`<style>`など、Tailwind CSSが参照を検出できない箇所から`var(--text-2xs)`のように直接参照するときは、読み込みに`theme(static)`を付けて、すべての変数を出力してください。

```css
@import "tailwindcss";
@import "@ceroan/kizami-typography" theme(static);
```

このとき値も変える場合は、上書き側も`@theme static`にしてください。

## 機能2：ルートのフォントサイズ調整

画面の幅に応じて、`html`の`font-size`を変えます。少し幅のある画面では、全体がわずかに大きくなります。

| 画面の幅 | `font-size` | ブラウザのフォントサイズが16pxの場合 |
|---|---|---|
| 390px未満 | 100% | 16px |
| 390px以上420px未満 | 102.5% | 16.4px |
| 420px以上 | 104.375% | 16.7px |

ルートのフォントサイズを変えると、remで指定した余白や幅などの値もすべて変わります。

## 個別に読み込む

kizami-typographyをパッケージ名だけで読み込むと、フォントサイズ拡張と、ルートのフォントサイズ調整の両方が機能します。片方だけ使うときは、`scale.css`（フォントサイズ拡張）か`root.css`（ルートのフォントサイズ調整）を個別に読み込みます。

フォントサイズ拡張だけを使う場合は、次のように書きます。

```css
@import "tailwindcss";
@import "@ceroan/kizami-typography/scale.css";
```

ルートのフォントサイズ調整だけを使う場合は、次のように書きます。

```css
@import "@ceroan/kizami-typography/root.css";
```

## ライセンス

MITライセンスです。詳しくは`LICENSE`を参照してください。
