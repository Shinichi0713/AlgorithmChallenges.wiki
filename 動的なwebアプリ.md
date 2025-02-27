## canvasを使う

<canvas>タグは、HTML5で導入された要素で、グラフィックを動的に描画するために使用されます。JavaScriptを使用して、2Dまたは3Dグラフィックを描画することができます。具体的には、以下のような用途に使用されます：

グラフやチャートの描画:

データビジュアライゼーションのために、折れ線グラフ、棒グラフ、円グラフなどを描画することができます。
ゲーム開発:

2Dゲームや3Dゲームのグラフィックを描画するために使用されます。リアルタイムでのアニメーションやインタラクションが可能です。
画像の操作:

画像のフィルタリングや加工、トランジション効果などを実装することができます。
カスタム描画:

任意の図形やパターン、テキストの描画が可能で、アニメーションやインタラクティブなグラフィックも作成できます。
<canvas>タグの使用例
以下は、<canvas>タグを使用して簡単な図形を描画する例です。

## つくりたいアプリ

上記のコードを、画像ではなく、WEBアプリ上の文字列をマウスオーバーした時に出来るでしょうか？

強調したい頂点のグループを、画像とは別に画面上に文字列として表示して、その文字列にマウスオーバーした際に強調表示するようにしたいです

説明
Flaskアプリケーション:

verticesリストに各頂点のデータとラベルを含めています。
index関数でHTMLテンプレートにデータを渡します。
HTMLテンプレート:

画像とキャンバスを表示します。キャンバスは画像の上に重ねて配置し、強調表示用に使用します。
各頂点グループに対応するラベルを表示します。
JavaScript:

ページが読み込まれたときに、各頂点ラベルにマウスオーバーイベントを追加します。
- highlightRegion関数は、指定された座標でキャンバス上に領域を描画します。
- removeHighlight関数は、キャンバスをクリアして強調表示を削除します。

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Image with Vertices</title>
    <style>
        .highlight {
            border: 2px solid red;
        }
    </style>
</head>
<body>
    <div>
        <img id="main-image" src="{{ url_for('static', filename='image.jpg') }}" alt="Image" style="position: relative;">
        <canvas id="highlight-canvas" style="position: absolute; left: 0; top: 0;"></canvas>
    </div>

    <div>
        {% for vertex in vertices %}
            <p class="vertex-label" id="label-{{ vertex.id }}" data-vertex-id="{{ vertex.id }}">
                {{ vertex.label }}
            </p>
        {% endfor %}
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const vertexData = {{ vertices|tojson }};
            const canvas = document.getElementById('highlight-canvas');
            const img = document.getElementById('main-image');
            canvas.width = img.width;
            canvas.height = img.height;

            vertexData.forEach(vertex => {
                const labelElement = document.getElementById(`label-${vertex.id}`);
                labelElement.addEventListener('mouseover', () => {
                    highlightRegion(vertex.coords);
                });
                labelElement.addEventListener('mouseout', () => {
                    removeHighlight();
                });
            });
        });

        function highlightRegion(coords) {
            const canvas = document.getElementById('highlight-canvas');
            const ctx = canvas.getContext('2d');
            ctx.clearRect(0, 0, canvas.width, canvas.height); // Clear previous highlights
            ctx.fillStyle = 'rgba(255, 0, 0, 0.3)';
            ctx.beginPath();
            ctx.moveTo(coords[0][0], coords[0][1]);
            coords.forEach(coord => {
                ctx.lineTo(coord[0], coord[1]);
            });
            ctx.closePath();
            ctx.fill();
        }

        function removeHighlight() {
            const canvas = document.getElementById('highlight-canvas');
            const ctx = canvas.getContext('2d');
            ctx.clearRect(0, 0, canvas.width, canvas.height);
        }
    </script>
</body>
</html>
```

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def index():
    # 頂点データの例
    vertices = [
        {'id': 1, 'coords': [(50, 50), (200, 50), (200, 200), (50, 200)], 'label': 'Region 1'},
        {'id': 2, 'coords': [(300, 50), (450, 50), (450, 200), (300, 200)], 'label': 'Region 2'},
    ]
    return render_template('index.html', vertices=vertices)

if __name__ == '__main__':
    app.run(debug=True)
```


## highlight-canvasの設定

```html
#highlight-canvas {
    position: absolute;
    top: 0;
    left: 0;
    pointer-events: none; /* Disable pointer events to allow interaction with the image */
}
```

position: absolute;を設定することで、#highlight-canvasは親要素である#containerを基準にして配置されます。
top: 0;とleft: 0;は、#highlight-canvasの左上隅を#containerの左上隅に揃えます。
これにより、キャンバスは画像の上に重なるように配置されます。

#### pointer-events: none;
pointer-events: none;を設定することで、#highlight-canvasはユーザーのマウスやタッチイベントを受け取らなくなります。
これにより、ユーザーがキャンバス上にマウスを移動させても、キャンバスが存在しないかのように振る舞い、その下にある画像や他の要素と自由にインタラクションできます。


