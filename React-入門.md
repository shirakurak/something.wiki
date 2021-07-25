# React 入門

## 1. Reactとは

Facebook社が開発したUIを構築するための機能が提供されていJavaScriptライブラリ​
Reactと似た役割をもつフレームワークとしては、Vue.jsとAngularがある​

**Tips ライブラリとフレームワークの違い​**
- ライブラリ​
  - 汎用的な機能を提供する再利用可能なクラス群​。設計上の判断はプログラマに依存する​。
- フレームワーク​
  - アプリケーション設計が既に成されているもの​。プログラマはその設計のひな型を肉付けする​。

[ライブラリとフレームワークの違い](https://xtech.nikkei.com/it/article/lecture/20070205/260697/)

## 2. Reactの特徴​

Reactの公式ページで3つのコンセプトが挙げられている

- Declarative(宣言的である)​
  - 「宣言的」＝条件と結果が明確にコードに記載されている状態のため、可読性が高い​
- Component-Based(コンポーネント指向である)​
  - アプリケーションの構成要素を小さい部品(コンポーネント)の集合としているため、状態の管理もしやすく拡張性がある​
- Learn Once, Write Anywhere(一度の学習で何度でも書ける)​
  - モバイルアプリ開発ではReact Nativeというクロスプラットフォームが使用できる​
  - VR開発ではReact VRというフレームワークで開発できる​

3点目を特徴としているあたりFacebook社の豪胆さ感じる​。
他の言語もわが社はバリバリ生み出していくが、​それらの基底はこのReactの設計思想にのっとるつもりだという宣言かと​。

## 3. Reactの基礎

### 3.1. JSX

HTML風に書けるJavaScriptの拡張構文​
JSXには以下のルールがある(重要なもののみ列挙)​

- ルート要素は1つだけ定義できる​
- すべてのタグを閉じる必要がある​
- classなどの属性は利用不可​

**javascriptで記述**
``` javascript
import React from 'react';​

function render() {​
  return React.createElement(​
    'ul',​
    null,​
    React.createElement('li', null, 'Foo'),​
    React.createElement('li', null, 'Bar')​
  ); ​
}​
```

**JSXで記述**
```JSX
import React from 'react';​

function render() {​
  return (​
    <ul>​
      <li>Foo</li>​
      <li>Bar</li>​
    </ul>​
  );​
}
```

#### 3.1.1. ルート要素は1つだけ定義できる

return文の中に複数のルート要素が存在するとエラーが発生する​

```JSX
function App() {​
  // ルート要素が複数あるのでエラー​
  return (​
    <p> Hello React</p>​
    <p> Hello Vue.js</p>  ​
  );​
}
```

↓ divタグを括る​、もしくはフラグメント(<></>)で要素を括る​

```JSX
function App() {​
  // divと違い、タグの階層を深くせずに済む​
  return (​
    <>​
      <p> Hello React</p>​
      <p> Hello Vue.js</p>​
    </>  ​
  );​
}
```

#### 3.1.2. すべてのタグを閉じる必要がある​

return文の中に閉じていないタグが存在するとエラーが発生する​

```JSX
function App() {​
  // <br>が閉じタグでないためエラー​
  return (​
    <div>​
      <p>​
        Hello React​
        <br>​
        Hello Vue.js​
      </p>
    </div>
  );​
}​
```

↓ タグは明示的に閉じる

```JSX
function App() {​
  return (​
    <div>​
      <p>​
        Hello React​
        // <br></br>でも可
        <br />​
        Hello Vue.js​
      </p>
    </div>
  );​
}​
```

#### 3.1.3. classなどの属性は利用不可

JSXはJavaScript構文の拡張のため、予約語であるclassやforなどの属性は利用できない​
利用したい場合は、代替のclassNameなどを用いる​

```JSX
function App() {​
  return (​
    <h1 className="heading">​
      Hello React​
    </h1>  ​
  );​
}​
```

↓ HTMLへの変換時に​class属性に書き換わる​

```HTML
<h1 class="heading">​
  Hello React​
</h1>  
```

### 3.2. コンポーネント​

コンポーネントとは、ページを構成するUI部品のこと​
Reactのコンポーネントは、大きく以下に分類できる​

**関数コンポーネント**

関数コンポーネントは以下のことができない​
- State(状態)の管理​
- ライフサイクルメソッドの定義​

```JSX
import React from 'react';​

function App(props) {​
  return (​
      <div className="App">​
        …中略…​
      </div>​
  );​
}
```

**クラスコンポーネント**

```JSX
import React from 'react';​

class App extends Component {​
  render() {​
    return (​
      <div className="App">​
        …中略…​
      </div>​
    );​
  }​
}
```

### 3.3. ライフサイクルメソッド​

コンポーネントは、最初に生成された後、Props/Stateの変化を受けて状態を変化させていき、最終的に文書ツリーから除去される際に破棄される。​
この生成から破棄までの流れをコンポーネントのライフサイクルという。​
[ライフサイクルメソッド](https://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/​)

- Props
  - コンポーネントのプロパティ値​
- State
  - コンポーネントの状態​

### 3.4. ルーティング

リクエストURLに応じて処理の受け渡し先(コンポーネント)を決定すること​
あるいは、その仕組みをルーティングという​​
[ReactRouter](https://reffect.co.jp/react/react-router#i-3)