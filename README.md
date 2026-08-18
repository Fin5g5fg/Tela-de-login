<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tela de Login</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background: linear-gradient(135deg, #4facfe, #00f2fe);
        }

        .login-card {
            background: #ffffff;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 360px;
        }

        .login-card h2 {
            margin-bottom: 24px;
            color: #333333;
            text-align: center;
        }

        .input-group {
            margin-bottom: 16px;
            position: relative;
        }

        .input-group label {
            display: block;
            margin-bottom: 6px;
            color: #666666;
            font-size: 14px;
        }

        .input-group input {
            width: 100%;
            padding: 10px 40px 10px 10px;
            border: 1px solid #cccccc;
            border-radius: 5px;
            font-size: 16px;
            transition: border-color 0.2s;
        }

        .input-group input:focus {
            border-color: #4facfe;
            outline: none;
            box-shadow: 0 0 0 3px rgba(79, 172, 254, 0.15);
        }

        .input-group input.erro {
            border-color: #e74c3c;
        }

        .toggle-senha {
            position: absolute;
            right: 10px;
            top: 36px;
            background: none;
            border: none;
            cursor: pointer;
            color: #888;
            font-size: 18px;
            padding: 0;
        }

        .toggle-senha:hover {
            color: #4facfe;
        }

        .erro-msg {
            font-size: 12px;
            color: #e74c3c;
            margin-top: 4px;
            display: none;
        }

        .btn-submit {
            width: 100%;
            padding: 11px;
            background: #4facfe;
            border: none;
            border-radius: 5px;
            color: #ffffff;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.3s;
            margin-top: 4px;
        }

        .btn-submit:hover {
            background: #00c6ff;
        }

        .btn-submit:active {
            transform: scale(0.98);
        }

        .link-esqueci {
            text-align: right;
            margin-bottom: 16px;
        }

        .link-esqueci a {
            font-size: 13px;
            color: #4facfe;
            text-decoration: none;
        }

        .link-esqueci a:hover {
            text-decoration: underline;
        }

        #mensagem {
            margin-top: 15px;
            text-align: center;
            font-size: 14px;
            padding: 8px;
            border-radius: 5px;
        }

        #mensagem.sucesso {
            background: #eafaf1;
            color: #27ae60;
        }

        #mensagem.falha {
            background: #fdecea;
            color: #e74c3c;
        }
    </style>
</head>
<body>

    <div class="login-card">
        <h2>Entrar</h2>
        <form id="formLogin" novalidate>

            <div class="input-group">
                <label for="usuario">Usuário</label>
                <input type="text" id="usuario" placeholder="Digite seu usuário">
                <span class="erro-msg" id="erroUsuario">Preencha o campo usuário.</span>
            </div>

            <div class="input-group">
                <label for="senha">Senha</label>
                <input type="password" id="senha" placeholder="Digite sua senha">
                <button type="button" class="toggle-senha" id="toggleSenha" aria-label="Mostrar senha">👁️</button>
                <span class="erro-msg" id="erroSenha">Preencha o campo senha.</span>
            </div>

            <div class="link-esqueci">
                <a href="#">Esqueci minha senha</a>
            </div>

            <button type="submit" class="btn-submit">Entrar</button>
        </form>
        <div id="mensagem"></div>
    </div>

    <script>
        const formLogin = document.getElementById('formLogin');
        const mensagem = document.getElementById('mensagem');
        const inputUsuario = document.getElementById('usuario');
        const inputSenha = document.getElementById('senha');
        const toggleSenha = document.getElementById('toggleSenha');
        const erroUsuario = document.getElementById('erroUsuario');
        const erroSenha = document.getElementById('erroSenha');

        // Mostrar/ocultar senha
        toggleSenha.addEventListener('click', function () {
            const visivel = inputSenha.type === 'text';
            inputSenha.type = visivel ? 'password' : 'text';
            toggleSenha.textContent = visivel ? '👁️' : '🙈';
            toggleSenha.setAttribute('aria-label', visivel ? 'Mostrar senha' : 'Ocultar senha');
        });

        // Limpar erro ao digitar
        inputUsuario.addEventListener('input', function () {
            inputUsuario.classList.remove('erro');
            erroUsuario.style.display = 'none';
        });

        inputSenha.addEventListener('input', function () {
            inputSenha.classList.remove('erro');
            erroSenha.style.display = 'none';
        });

        // Validação e login
        formLogin.addEventListener('submit', function (event) {
            event.preventDefault();

            const usuario = inputUsuario.value.trim();
            const senha = inputSenha.value.trim();
            let valido = true;

            // Valida campos vazios
            if (!usuario) {
                inputUsuario.classList.add('erro');
                erroUsuario.style.display = 'block';
                valido = false;
            }

            if (!senha) {
                inputSenha.classList.add('erro');
                erroSenha.style.display = 'block';
                valido = false;
            }

            if (!valido) return;

            // Credenciais (em projeto real, validação seria feita no servidor)
            const usuarioCorreto = "admin";
            const senhaCorreta = "123456";

            mensagem.className = '';
            if (usuario === usuarioCorreto && senha === senhaCorreta) {
                mensagem.classList.add('sucesso');
                mensagem.textContent = "✅ Login realizado com sucesso!";
            } else {
                mensagem.classList.add('falha');
                mensagem.textContent = "❌ Usuário ou senha incorretos.";
            }
        });
    </script>
</body>
</html>
