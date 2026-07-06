<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Minha Lista de Tarefas</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        .container {
            background-color: white;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
            width: 100%;
            max-width: 400px;
        }
        h1 {
            color: #333;
            margin-bottom: 20px;
            font-size: 24px;
            text-align: center;
        }
        .input-group {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
        }
        input {
            flex: 1;
            padding: 10px;
            border: 2px solid #ddd;
            border-radius: 6px;
            font-size: 16px;
            outline: none;
        }
        input:focus {
            border-color: #764ba2;
        }
        button {
            padding: 10px 15px;
            background-color: #764ba2;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-weight: bold;
        }
        button:hover {
            background-color: #5a377d;
        }
        ul {
            list-style: none;
        }
        li {
            padding: 12px;
            background-color: #f9f9f9;
            border-bottom: 1px solid #eee;
            cursor: pointer;
            border-radius: 4px;
            margin-bottom: 8px;
            transition: 0.2s;
        }
        li:hover {
            background-color: #f1f1f1;
        }
        li.completed {
            text-decoration: line-through;
            color: #aaa;
            background-color: #e9e9e9;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>Minhas Tarefas</h1>
    <div class="input-group">
        <input type="text" id="taskInput" placeholder="Nova tarefa...">
        <button onclick="addTask()">Adicionar</button>
    </div>
    <ul id="taskList">
        <li>Aprender a programar</li>
        <li>Criar meu repositório no GitHub</li>
    </ul>
</div>

<script>
    // Função para adicionar nova tarefa
    function addTask() {
        const input = document.getElementById('taskInput');
        const taskText = input.value.trim();
        
        if (taskText !== '') {
            const ul = document.getElementById('taskList');
            const li = document.createElement('li');
            li.textContent = taskText;
            
            // Evento para riscar a tarefa ao clicar
            li.addEventListener('click', function() {
                li.classList.toggle('completed');
            });
            
            ul.appendChild(li);
            input.value = ''; // Limpa o campo
        }
    } // <- Fechamento da função que faltava
</script>

</body>
</html>
