<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Meu Blog Tech</title>

    <style>
        body {
            font-family: 'Times New Roman', Times, serif;
            margin: 0;
            padding: 20px;
            background-color: #f4f4f4;
            display: flex;
            justify-content: center;
        }

        .container {
            width: 100%;
            max-width: 800px;
            background-color: #ffffff;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        }

        header {
            background-color: #1c3d5a;
            color: #ffffff;
            text-align: center;
            padding: 40px 20px;
        }

        header h1 {
            margin: 0 0 15px 0;
            font-size: 2.2rem;
        }

        header p {
            margin: 0;
            font-size: 1rem;
            font-family: Arial, sans-serif;
        }

        .post {
            display: flex;
            padding: 30px;
            border-bottom: 1px solid #eeeeee;
        }

        .post:last-child {
            border-bottom: none;
        }

        .icon-container {
            flex-shrink: 0;
            width: 60px;
            margin-right: 20px;
            font-size: 40px;
            text-align: center;
        }

        .post-content {
            flex: 1;
        }

        .post-content h2 {
            color: #1c3d5a;
            margin: 0 0 15px 0;
            font-size: 1.5rem;
        }

        .author {
            font-family: Arial, sans-serif;
            font-weight: bold;
            color: #1c3d5a;
            font-size: 0.9rem;
            margin-bottom: 15px;
        }

        .description {
            color: #333333;
            line-height: 1.5;
            margin-bottom: 15px;
        }

        .interactions {
            display: flex;
            gap: 10px;
        }

        .btn {
            background-color: #f9f9f9;
            border: 1px solid #cccccc;
            padding: 6px 12px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 0.85rem;
            display: flex;
            align-items: center;
            gap: 5px;
            color: #333333;
            transition: 0.2s;
        }

        .btn:hover {
            background-color: #eeeeee;
            transform: scale(1.03);
        }

        .btn:active {
            transform: scale(0.97);
        }
    </style>
</head>

<body>

    <div class="container">

        <header>
            <h1>Meu Blog Tech</h1>
            <p>Vou compartilhar conhecimentos sobre tecnologia e programação</p>
        </header>

        <main>

            <!-- PRIMEIRO POST -->
            <article class="post">

                <div class="icon-container">
                    📖
                </div>

                <div class="post-content">

                    <h2>Meu primeiro post</h2>

                    <div class="author">
                        Por: André Dutra
                    </div>

                    <p class="description">
                        Boas-vindas ao meu novo blog! Aqui vou compartilhar
                        dicas de programação e curiosidades da área de tecnologia.
                    </p>

                    <div class="interactions">

                        <button class="btn" onclick="curtir(this)">
                            ❤️ <span>0</span>
                        </button>

                        <button class="btn" onclick="curtir(this)">
                            👍 <span>0</span>
                        </button>

                    </div>

                </div>
            </article>


            <!-- SEGUNDO POST -->
            <article class="post">

                <div class="icon-container">
                    📖
                </div>

                <div class="post-content">

                    <h2>Meu segundo post</h2>

                    <div class="author">
                        Por: André Dutra
                    </div>

                    <p class="description">
                        Neste post vou compartilhar mais dicas de programação,
                        tecnologia e desenvolvimento de sistemas.
                    </p>

                    <div class="interactions">

                        <button class="btn" onclick="curtir(this)">
                            ❤️ <span>0</span>
                        </button>

                        <button class="btn" onclick="curtir(this)">
                            👍 <span>0</span>
                        </button>

                    </div>

                </div>
            </article>

        </main>

    </div>


    <!-- JAVASCRIPT -->
    <script>

        function curtir(botao) {

            // Encontra o número dentro do botão
            const contador = botao.querySelector("span");

            // Converte o texto para número
            let numero = parseInt(contador.textContent);

            // Adiciona 1
            numero++;

            // Atualiza o número na tela
            contador.textContent = numero;
        }

    </script>

</body>
</html>
