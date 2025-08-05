# LoasSeguro
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LoasSeguro App</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');
        body { font-family: 'Inter', sans-serif; }
    </style>
</head>
<body class="bg-slate-50">
    <div id="app" class="flex flex-col min-h-screen max-w-md mx-auto bg-white shadow-2xl rounded-3xl overflow-hidden border border-slate-200">
        
        <!-- Cabeçalho com Logo Vetorial e Título -->
        <header class="bg-gradient-to-r from-blue-900 to-indigo-800 text-white p-5 flex items-center justify-center shadow-lg">
            <!-- Logo Vetorial da Cruz em Verde Musgo -->
            <svg class="h-10 w-10 mr-4" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                <path d="M12 2C6.47715 2 2 6.47715 2 12C2 17.5228 6.47715 22 12 22C17.5228 22 22 17.5228 22 12C22 6.47715 17.5228 2 12 2ZM12 4C16.4183 4 20 7.58172 20 12C20 16.4183 16.4183 20 12 20C7.58172 20 4 16.4183 4 12C4 7.58172 7.58172 4 12 4Z" fill="#7C996B"/>
                <path d="M13 12H16C16.5523 12 17 11.5523 17 11C17 10.4477 16.5523 10 16 10H13V7C13 6.44772 12.5523 6 12 6C11.4477 6 11 6.44772 11 7V10H8C7.44772 10 7 10.4477 7 11C7 11.5523 7.44772 12 8 12H11V15C11 15.5523 11.4477 16 12 16C12.5523 16 13 15.5523 13 15V12Z" fill="#7C996B"/>
            </svg>
            <span class="font-extrabold text-3xl tracking-tight">LoasSeguro</span>
        </header>

        <!-- Conteúdo Principal -->
        <main id="main-content" class="flex-1 overflow-y-auto p-6">
            <!-- O conteúdo das telas será injetado aqui pelo JavaScript -->
        </main>
        
        <!-- Navegação Inferior -->
        <nav class="bg-white border-t border-slate-200 p-3 shadow-inner">
            <ul class="flex justify-around">
                <li>
                    <button class="nav-button flex flex-col items-center p-2 rounded-xl text-slate-500 hover:text-blue-800 transition-colors duration-200" data-page="home">
                        <span class="text-2xl">🏠</span>
                        <span class="text-xs font-medium mt-1">Início</span>
                    </button>
                </li>
                <li>
                    <button class="nav-button flex flex-col items-center p-2 rounded-xl text-slate-500 hover:text-blue-800 transition-colors duration-200" data-page="form">
                        <span class="text-2xl">📝</span>
                        <span class="text-xs font-medium mt-1">Formulário</span>
                    </button>
                </li>
                <li>
                    <button class="nav-button flex flex-col items-center p-2 rounded-xl text-slate-500 hover:text-blue-800 transition-colors duration-200" data-page="dashboard">
                        <span class="text-2xl">📊</span>
                        <span class="text-xs font-medium mt-1">Painel Dev</span>
                    </button>
                </li>
            </ul>
        </nav>

        <!-- Modal para Notificações -->
        <div id="modal-container" class="hidden fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4">
            <div class="bg-white p-6 rounded-2xl shadow-2xl text-center max-w-sm w-full">
                <p id="modal-message" class="text-lg font-semibold text-slate-800 mb-4"></p>
                <button id="modal-close-btn" class="bg-blue-800 text-white px-6 py-3 rounded-xl font-bold hover:bg-blue-900 transition-colors duration-200">
                    OK
                </button>
            </div>
        </div>
    </div>

    <script>
        // Placeholder para armazenar dados simulados do formulário
        let submittedData = [];

        const mainContent = document.getElementById('main-content');
        const navButtons = document.querySelectorAll('.nav-button');
        const modalContainer = document.getElementById('modal-container');
        const modalMessage = document.getElementById('modal-message');
        const modalCloseBtn = document.getElementById('modal-close-btn');

        // Função para mostrar a modal
        function showModal(message) {
            modalMessage.textContent = message;
            modalContainer.classList.remove('hidden');
        }

        // Função para esconder a modal
        function hideModal() {
            modalContainer.classList.add('hidden');
        }

        // Renderiza a tela de Login/Cadastro
        function renderLogin() {
            mainContent.innerHTML = `
                <div class="flex flex-col items-center p-4">
                    <img src="https://placehold.co/150x150/00008B/FFFFFF?text=LoasSeguro" alt="Logo LoasSeguro" class="mb-6 rounded-full shadow-lg">
                    <h2 class="text-3xl font-bold mb-6 text-slate-800">Acesso ao LoasSeguro</h2>
                    
                    <!-- Abas de Login e Cadastro -->
                    <div class="flex w-full mb-6 bg-slate-200 p-1 rounded-2xl shadow-inner">
                        <button id="login-tab" class="flex-1 py-3 rounded-xl font-bold bg-white text-blue-800 shadow-md transition-colors duration-200">Login</button>
                        <button id="signup-tab" class="flex-1 py-3 rounded-xl font-bold text-slate-600 transition-colors duration-200">Criar Conta</button>
                    </div>

                    <!-- Formulário de Login -->
                    <form id="login-form" class="w-full space-y-4">
                        <input type="email" placeholder="E-mail" class="w-full p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all">
                        <input type="password" placeholder="Senha" class="w-full p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all">
                        <button type="submit" class="w-full bg-gradient-to-r from-blue-800 to-blue-600 text-white font-bold py-4 rounded-xl shadow-lg hover:from-blue-900 hover:to-indigo-700 transition-colors">Entrar</button>
                    </form>

                    <!-- Formulário de Cadastro (Inicialmente oculto) -->
                    <form id="signup-form" class="w-full space-y-4 hidden">
                        <input type="text" placeholder="Nome Completo" class="w-full p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all">
                        <input type="email" placeholder="E-mail" class="w-full p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all">
                        <input type="password" placeholder="Senha" class="w-full p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all">
                        <button type="submit" class="w-full bg-gradient-to-r from-green-600 to-emerald-500 text-white font-bold py-4 rounded-xl shadow-lg hover:from-green-700 hover:to-emerald-600 transition-colors">Criar Conta</button>
                    </form>
                </div>
            `;
            
            const loginTab = document.getElementById('login-tab');
            const signupTab = document.getElementById('signup-tab');
            const loginForm = document.getElementById('login-form');
            const signupForm = document.getElementById('signup-form');

            loginTab.addEventListener('click', () => {
                loginTab.classList.add('bg-white', 'text-blue-800', 'shadow-md');
                loginTab.classList.remove('text-slate-600');
                signupTab.classList.remove('bg-white', 'text-blue-800', 'shadow-md');
                signupTab.classList.add('text-slate-600');
                loginForm.classList.remove('hidden');
                signupForm.classList.add('hidden');
            });
            signupTab.addEventListener('click', () => {
                signupTab.classList.add('bg-white', 'text-blue-800', 'shadow-md');
                signupTab.classList.remove('text-slate-600');
                loginTab.classList.remove('bg-white', 'text-blue-800', 'shadow-md');
                loginTab.classList.add('text-slate-600');
                signupForm.classList.remove('hidden');
                loginForm.classList.add('hidden');
            });

            // Simulação de envio de formulários
            loginForm.addEventListener('submit', (e) => {
                e.preventDefault();
                showModal('Login realizado com sucesso! (Simulação)');
            });
            signupForm.addEventListener('submit', (e) => {
                e.preventDefault();
                showModal('Conta criada com sucesso! (Simulação)');
            });
        }

        // Renderiza o Formulário de Aplicação LOAS
        function renderForm() {
            mainContent.innerHTML = `
                <div class="p-4">
                    <h2 class="text-3xl font-bold mb-4 text-slate-800">Formulário de Aplicação</h2>
                    <p class="text-sm text-slate-600 mb-6 font-medium">Preencha o formulário com dados precisos para a solicitação do benefício BPC/LOAS. Todos os campos são obrigatórios para uma análise eficiente.</p>
                    
                    <form id="loas-form" class="space-y-6">
                        <!-- Módulo 1: Dados Pessoais -->
                        <div class="bg-white p-6 rounded-2xl shadow-md border border-slate-200">
                            <h3 class="text-xl font-bold text-slate-800 mb-4">Módulo 1: Dados do Requerente</h3>
                            <div class="space-y-4">
                                <div class="flex flex-col">
                                    <label for="nome" class="text-sm font-semibold mb-1 text-slate-700">Nome Completo</label>
                                    <input type="text" id="nome" name="nome" placeholder="Nome conforme documento" class="p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all" required>
                                </div>
                                <div class="flex flex-col">
                                    <label for="cpf" class="text-sm font-semibold mb-1 text-slate-700">CPF</label>
                                    <input type="text" id="cpf" name="cpf" placeholder="000.000.000-00" class="p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all" required>
                                </div>
                                <div class="flex flex-col">
                                    <label for="dataNascimento" class="text-sm font-semibold mb-1 text-slate-700">Data de Nascimento</label>
                                    <input type="date" id="dataNascimento" name="dataNascimento" class="p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all" required>
                                </div>
                                <div class="flex flex-col">
                                    <label for="estadoCivil" class="text-sm font-semibold mb-1 text-slate-700">Estado Civil</label>
                                    <select id="estadoCivil" name="estadoCivil" class="p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all" required>
                                        <option value="">Selecione...</option>
                                        <option value="solteiro">Solteiro(a)</option>
                                        <option value="casado">Casado(a)</option>
                                        <option value="divorciado">Divorciado(a)</option>
                                        <option value="viuvo">Viúvo(a)</option>
                                    </select>
                                </div>
                            </div>
                        </div>

                        <!-- Módulo 2: Informações do Benefício -->
                        <div class="bg-white p-6 rounded-2xl shadow-md border border-slate-200">
                            <h3 class="text-xl font-bold text-slate-800 mb-4">Módulo 2: Informações do Benefício</h3>
                            <div class="space-y-4">
                                <div class="flex flex-col">
                                    <label for="tipoBeneficiario" class="text-sm font-semibold mb-1 text-slate-700">Tipo de Beneficiário</label>
                                    <select id="tipoBeneficiario" name="tipoBeneficiario" class="p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all" required>
                                        <option value="">Selecione...</option>
                                        <option value="idoso">Idoso (65+)</option>
                                        <option value="deficiencia">Pessoa com Deficiência</option>
                                    </select>
                                </div>
                                <div class="flex flex-col">
                                    <label for="laudo" class="text-sm font-semibold mb-1 text-slate-700">Laudo Médico (Foto/Documento)</label>
                                    <input type="file" id="laudo" name="laudo" accept="image/*,.pdf" class="p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all">
                                </div>
                                <div class="flex flex-col">
                                    <label for="nis" class="text-sm font-semibold mb-1 text-slate-700">Número do NIS</label>
                                    <input type="text" id="nis" name="nis" placeholder="Número de Identificação Social" class="p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all" required>
                                </div>
                            </div>
                        </div>

                        <!-- Módulo 3: Dados de Renda Familiar -->
                        <div class="bg-white p-6 rounded-2xl shadow-md border border-slate-200">
                            <h3 class="text-xl font-bold text-slate-800 mb-4">Módulo 3: Dados de Renda Familiar</h3>
                            <div class="space-y-4">
                                <p class="text-sm text-slate-600 mb-2 font-medium">
                                    A renda per capita (por pessoa) da sua família não pode ser superior a **1/4 (um quarto) do salário mínimo vigente**.
                                </p>
                                <div class="flex flex-col">
                                    <label for="totalRenda" class="text-sm font-semibold mb-1 text-slate-700">Renda Familiar Mensal Total (R$)</label>
                                    <input type="number" id="totalRenda" name="totalRenda" placeholder="0,00" class="p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all" required>
                                </div>
                                <div class="flex flex-col">
                                    <label for="numeroMembros" class="text-sm font-semibold mb-1 text-slate-700">Número de Membros na Família</label>
                                    <input type="number" id="numeroMembros" name="numeroMembros" placeholder="Ex: 3" class="p-4 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all" required>
                                </div>
                            </div>
                        </div>
                        
                        <button type="submit" class="w-full bg-gradient-to-r from-blue-800 to-indigo-600 text-white font-bold py-4 rounded-xl shadow-lg hover:from-blue-900 hover:to-indigo-700 transition-colors">
                            Enviar Formulário
                        </button>
                    </form>
                </div>
            `;
            
            // Simulação de envio de formulário
            const form = document.getElementById('loas-form');
            form.addEventListener('submit', (e) => {
                e.preventDefault();
                const formData = new FormData(form);
                const data = {};
                for (const [key, value] of formData.entries()) {
                    data[key] = value;
                }
                data.id = `LOAS-${Math.floor(Math.random() * 10000)}`;
                data.status = 'Pendente';
                submittedData.push(data);
                showModal('Formulário enviado com sucesso! Aguarde a análise. (Simulação)');
                form.reset();
            });
        }

        // Renderiza o Painel do Desenvolvedor
        function renderDashboard() {
            mainContent.innerHTML = `
                <div class="p-4">
                    <h2 class="text-3xl font-bold mb-4 text-slate-800">Painel do Desenvolvedor</h2>
                    <p class="text-sm text-slate-600 mb-6 font-medium">Visualização dos dados simulados dos formulários enviados.</p>
                    
                    ${submittedData.length === 0 ? `
                        <p class="text-center text-lg text-slate-600 mt-12">Nenhum formulário enviado ainda.</p>
                    ` : `
                        <div class="overflow-x-auto bg-white rounded-2xl shadow-md border border-slate-200">
                            <table class="min-w-full table-auto">
                                <thead>
                                    <tr class="bg-slate-200 text-slate-600 uppercase text-sm leading-normal">
                                        <th class="py-3 px-6 text-left">ID da Solicitação</th>
                                        <th class="py-3 px-6 text-left">Nome</th>
                                        <th class="py-3 px-6 text-left">CPF</th>
                                        <th class="py-3 px-6 text-left">Status</th>
                                    </tr>
                                </thead>
                                <tbody class="text-slate-600 text-sm font-medium">
                                    ${submittedData.map(item => `
                                        <tr class="border-b border-slate-200 hover:bg-slate-100">
                                            <td class="py-4 px-6 text-left whitespace-nowrap">${item.id}</td>
                                            <td class="py-4 px-6 text-left">${item.nome}</td>
                                            <td class="py-4 px-6 text-left">${item.cpf}</td>
                                            <td class="py-4 px-6 text-left">
                                                <span class="bg-amber-200 text-amber-600 py-1 px-3 rounded-full text-xs font-bold">${item.status}</span>
                                            </td>
                                        </tr>
                                    `).join('')}
                                </tbody>
                            </table>
                        </div>
                    `}
                </div>
            `;
        }
        
        // Renderiza a tela de Início (Home)
        function renderHome() {
            mainContent.innerHTML = `
                <div class="flex flex-col items-center p-4">
                    <h2 class="text-3xl font-bold text-center text-slate-800 mb-6">
                        O futuro com <span class="text-blue-800">mais segurança</span>
                    </h2>
                    <p class="text-center text-slate-600 mb-8 font-medium">
                        Se você é idoso ou pessoa com deficiência com renda per capita familiar de até **1/4 do salário mínimo**, o LoasSeguro te ajuda a dar o primeiro passo para obter o benefício BPC/LOAS.
                    </p>
                    
                    <div class="grid grid-cols-1 gap-6 w-full">
                        <div class="bg-white rounded-2xl shadow-md p-6 text-center border border-slate-200">
                            <img src="https://placehold.co/150x150/e0e7ff/1e40af?text=Apoio+a+Idosos" alt="Imagem gerada por IA de um idoso e uma idosa sorrindo" class="mx-auto rounded-full mb-4 shadow-sm">
                            <h3 class="font-bold text-xl text-slate-800">Apoio a Idosos</h3>
                            <p class="text-sm text-slate-600 mt-2 font-medium">
                                Para brasileiros com 65 anos ou mais, garantindo uma vida digna e tranquila.
                            </p>
                        </div>
                        <div class="bg-white rounded-2xl shadow-md p-6 text-center border border-slate-200">
                            <img src="https://placehold.co/150x150/e0e7ff/1e40af?text=Suporte+a+PCD" alt="Imagem gerada por IA de uma pessoa em cadeira de rodas sorrindo" class="mx-auto rounded-full mb-4 shadow-sm">
                            <h3 class="font-bold text-xl text-slate-800">Suporte a PCD</h3>
                            <p class="text-sm text-slate-600 mt-2 font-medium">
                                Para quem possui deficiência de qualquer idade, sem limite mínimo, assegurando seus direitos.
                            </p>
                        </div>
                    </div>

                    <button onclick="handleNavigation('form')" class="mt-8 w-full bg-gradient-to-r from-green-600 to-emerald-500 text-white font-bold py-4 px-6 rounded-xl text-lg shadow-lg hover:from-green-700 hover:to-emerald-600 transition-colors">
                        Iniciar Minha Aplicação
                    </button>
                </div>
            `;
        }
        
        // Lida com a navegação entre as telas
        function handleNavigation(page) {
            navButtons.forEach(btn => {
                btn.classList.remove('text-blue-800', 'bg-slate-200', 'shadow-sm');
                btn.classList.add('text-slate-500');
            });
            const activeNavButton = document.querySelector(`[data-page="${page}"]`);
            if (activeNavButton) {
                activeNavButton.classList.remove('text-slate-500');
                activeNavButton.classList.add('text-blue-800', 'bg-slate-200', 'shadow-sm');
            }
            
            switch (page) {
                case 'home':
                    renderHome();
                    break;
                case 'form':
                    renderForm();
                    break;
                case 'dashboard':
                    renderDashboard();
                    break;
                case 'login':
                    renderLogin();
                    break;
                default:
                    renderHome();
                    break;
            }
        }
        
        // Event Listeners
        navButtons.forEach(button => {
            button.addEventListener('click', (e) => {
                const page = e.currentTarget.dataset.page;
                handleNavigation(page);
            });
        });

        modalCloseBtn.addEventListener('click', hideModal);

        // Inicializa o aplicativo na tela inicial
        window.onload = () => {
            handleNavigation('home');
        };
    </script>
</body>
</html>
