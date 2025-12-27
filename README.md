# mensajeria-barroso[index.html](https://github.com/user-attachments/files/24352531/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Panel de Gestión - Mensajería Barroso</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .fade-in {
            animation: fadeIn 0.5s ease-out;
        }
        .loading {
            border: 3px solid #f3f3f3;
            border-top: 3px solid #8B5CF6;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            animation: spin 1s linear infinite;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body class="bg-gradient-to-br from-purple-50 to-blue-50 min-h-screen">
    <div id="app" class="p-4 max-w-7xl mx-auto">
        <div id="loading" class="flex flex-col items-center justify-center min-h-screen">
            <div class="loading"></div>
            <p class="mt-4 text-gray-600 text-lg">Cargando pedidos...</p>
        </div>

        <div id="content" class="hidden">
            <div class="bg-white rounded-lg shadow-lg p-6 mb-6 fade-in">
                <div class="flex items-center justify-between mb-4">
                    <div>
                        <h1 class="text-3xl font-bold text-purple-900">Mensajería Barroso</h1>
                        <p class="text-gray-600">Panel de Gestión de Pedidos</p>
                    </div>
                    <svg class="w-12 h-12 text-purple-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"></path>
                    </svg>
                </div>
                
                <div class="grid grid-cols-2 md:grid-cols-4 gap-4 mt-6">
                    <div class="bg-yellow-50 rounded-lg p-4 border-2 border-yellow-200">
                        <p class="text-yellow-600 text-sm font-medium">Pendientes</p>
                        <p class="text-2xl font-bold text-yellow-800" id="stat-pendiente">0</p>
                    </div>
                    <div class="bg-blue-50 rounded-lg p-4 border-2 border-blue-200">
                        <p class="text-blue-600 text-sm font-medium">En Proceso</p>
                        <p class="text-2xl font-bold text-blue-800" id="stat-proceso">0</p>
                    </div>
                    <div class="bg-green-50 rounded-lg p-4 border-2 border-green-200">
                        <p class="text-green-600 text-sm font-medium">Completados</p>
                        <p class="text-2xl font-bold text-green-800" id="stat-completado">0</p>
                    </div>
                    <div class="bg-purple-50 rounded-lg p-4 border-2 border-purple-200">
                        <p class="text-purple-600 text-sm font-medium">Total</p>
                        <p class="text-2xl font-bold text-purple-800" id="stat-total">0</p>
                    </div>
                </div>

                <button onclick="loadOrders()" class="mt-4 w-full md:w-auto bg-purple-600 hover:bg-purple-700 text-white px-6 py-2 rounded-lg font-medium transition">
                    🔄 Actualizar Pedidos
                </button>
            </div>

            <div class="bg-white rounded-lg shadow-lg p-4 mb-6 fade-in">
                <div class="flex flex-col md:flex-row gap-4 items-stretch md:items-center">
                    <input type="text" id="searchInput" placeholder="Buscar por nombre o teléfono..." onkeyup="filterOrders()" class="flex-1 px-4 py-2 border-2 border-gray-300 rounded-lg focus:outline-none focus:border-purple-500"/>
                    <div class="flex gap-2 flex-wrap">
                        <button onclick="setFilter('all')" id="filter-all" class="filter-btn px-4 py-2 rounded-lg font-medium transition bg-purple-600 text-white">Todos</button>
                        <button onclick="setFilter('pendiente')" id="filter-pendiente" class="filter-btn px-4 py-2 rounded-lg font-medium transition bg-gray-200 text-gray-700 hover:bg-gray-300">Pendientes</button>
                        <button onclick="setFilter('en-proceso')" id="filter-en-proceso" class="filter-btn px-4 py-2 rounded-lg font-medium transition bg-gray-200 text-gray-700 hover:bg-gray-300">En Proceso</button>
                        <button onclick="setFilter('completado')" id="filter-completado" class="filter-btn px-4 py-2 rounded-lg font-medium transition bg-gray-200 text-gray-700 hover:bg-gray-300">Completados</button>
                    </div>
                </div>
            </div>

            <div id="ordersList" class="space-y-4"></div>

            <div id="emptyState" class="hidden bg-white rounded-lg shadow-lg p-12 text-center">
                <svg class="w-16 h-16 text-gray-400 mx-auto mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"></path>
                </svg>
                <p class="text-gray-600 text-lg">No hay pedidos que mostrar</p>
                <p class="text-gray-500 text-sm mt-2">Los pedidos aparecerán aquí cuando los clientes llenen el formulario</p>
            </div>
        </div>
    </div>

    <script>
        const SCRIPT_URL = 'https://script.google.com/macros/s/AKfycbzw-W5OmyX9bDjLkEchRot7Rloclvo8RFzZ6SihjPgNSgEXPIRqxQQNKHnBd_QRTco/exec';
        
        let allOrders = [];
        let currentFilter = 'all';

        window.onload = function() {
            loadOrders();
        };

        async function loadOrders() {
            try {
                document.getElementById('loading').classList.remove('hidden');
                document.getElementById('content').classList.add('hidden');

                const response = await fetch(SCRIPT_URL);
                const data = await response.json();
                
                allOrders = data;
                displayOrders();
                updateStats();
                
                document.getElementById('loading').classList.add('hidden');
                document.getElementById('content').classList.remove('hidden');
            } catch (error) {
                console.error('Error:', error);
                document.getElementById('loading').innerHTML = `
                    <div class="text-center">
                        <p class="text-red-600 text-lg font-bold">❌ Error al cargar los pedidos</p>
                        <p class="text-gray-600 mt-2">Verifica que tu URL de Apps Script sea correcta</p>
                        <p class="text-sm text-gray-500 mt-4 break-all">URL: ${SCRIPT_URL}</p>
                        <button onclick="location.reload()" class="mt-4 bg-purple-600 hover:bg-purple-700 text-white px-6 py-2 rounded-lg">🔄 Reintentar</button>
                    </div>
                `;
            }
        }

        function displayOrders() {
            const ordersList = document.getElementById('ordersList');
            const emptyState = document.getElementById('emptyState');
            const searchTerm = document.getElementById('searchInput').value.toLowerCase();
            
            const filteredOrders = allOrders.filter(order => {
                const matchesFilter = currentFilter === 'all' || order.Estado === currentFilter;
                const matchesSearch = order['Nombre completo']?.toLowerCase().includes(searchTerm) || order['Número de teléfono (WhatsApp)']?.toString().includes(searchTerm);
                return matchesFilter && matchesSearch;
            });

            if (filteredOrders.length === 0) {
                ordersList.innerHTML = '';
                emptyState.classList.remove('hidden');
                return;
            }

            emptyState.classList.add('hidden');
            ordersList.innerHTML = filteredOrders.map(order => createOrderCard(order)).join('');
        }

        function createOrderCard(order) {
            const statusColors = {'pendiente': 'bg-yellow-100 text-yellow-800 border-yellow-300', 'en-proceso': 'bg-blue-100 text-blue-800 border-blue-300', 'completado': 'bg-green-100 text-green-800 border-green-300'};
            const statusText = {'pendiente': 'Pendiente', 'en-proceso': 'En Proceso', 'completado': 'Completado'};
            const isFragil = order['¿El paquete es frágil?'] === 'Sí';
            const telefono = order['Número de teléfono (WhatsApp)'] || '';
            const nombre = order['Nombre completo'] || '';

            return `
                <div class="bg-white rounded-lg shadow-lg overflow-hidden fade-in">
                    <div class="p-6">
                        <div class="flex flex-col md:flex-row justify-between items-start mb-4 gap-4">
                            <div class="flex-1">
                                <div class="flex flex-wrap items-center gap-3 mb-2">
                                    <h3 class="text-xl font-bold text-gray-900">${nombre}</h3>
                                    <span class="px-3 py-1 rounded-full text-xs font-bold border-2 ${statusColors[order.Estado] || statusColors['pendiente']}">${statusText[order.Estado] || 'Pendiente'}</span>
                                    ${isFragil ? '<span class="px-3 py-1 rounded-full text-xs font-bold bg-red-100 text-red-800 border-2 border-red-300">⚠️ FRÁGIL</span>' : ''}
                                </div>
                                <p class="text-sm text-gray-500">${order['Marca temporal'] || ''}</p>
                                ${order['Nombre del negocio (si aplica)'] ? `<p class="text-sm text-purple-600 font-medium">Empresa: ${order['Nombre del negocio (si aplica)']}</p>` : ''}
                            </div>
                            <button onclick="openWhatsApp('${telefono}', '${nombre}')" class="bg-green-500 hover:bg-green-600 text-white px-4 py-2 rounded-lg flex items-center gap-2 transition font-medium whitespace-nowrap">📱 WhatsApp</button>
                        </div>
                        <div class="grid md:grid-cols-2 gap-6 mb-4">
                            <div class="space-y-3">
                                <div class="flex items-start gap-3 p-3 bg-purple-50 rounded-lg"><span class="text-2xl">📍</span><div><p class="text-sm font-semibold text-purple-900">Retiro</p><p class="text-sm text-gray-700">${order['Dirección para retirar'] || ''}</p></div></div>
                                <div class="flex items-start gap-3 p-3 bg-blue-50 rounded-lg"><span class="text-2xl">📍</span><div><p class="text-sm font-semibold text-blue-900">Entrega</p><p class="text-sm text-gray-700">${order['Dirección de entrega'] || ''}</p></div></div>
                                <div class="flex items-center gap-3 p-3 bg-gray-50 rounded-lg"><span class="text-2xl">👤</span><div><p class="text-sm font-semibold text-gray-900">Contacto Entrega</p><p class="text-sm text-gray-700">${order['Contacto para entrega (Nombre y WhatsApp)'] || ''}</p></div></div>
                            </div>
                            <div class="space-y-3">
                                <div class="flex items-center gap-3 p-3 bg-indigo-50 rounded-lg"><span class="text-2xl">📦</span><div><p class="text-sm font-semibold text-indigo-900">Servicio</p><p class="text-sm text-gray-700">${order['Tipo de servicio'] || ''}</p></div></div>
                                <div class="flex items-center gap-3 p-3 bg-orange-50 rounded-lg"><span class="text-2xl">🕐</span><div><p class="text-sm font-semibold text-orange-900">Horario</p><p class="text-sm text-gray-700">${order['Horario deseado'] || ''}</p></div></div>
                                <div class="flex items-center gap-3 p-3 bg-green-50 rounded-lg"><span class="text-2xl">💰</span><div><p class="text-sm font-semibold text-green-900">Pago</p><p class="text-sm text-gray-700">${order['Forma de pago'] || ''}${order['¿Desea pago contra entrega?'] === 'Sí' && order['Monto a cobrar en su entrega (si aplica)'] ? ` <span class="ml-2 font-bold">₡${order['Monto a cobrar en su entrega (si aplica)']}</span>` : ''}</p></div></div>
                            </div>
                        </div>
                        ${order['Observaciones adicionales'] ? `<div class="mb-4 p-3 bg-yellow-50 rounded-lg border-l-4 border-yellow-400"><p class="text-sm font-semibold text-yellow-900 mb-1">Observaciones:</p><p class="text-sm text-gray-700">${order['Observaciones adicionales']}</p></div>` : ''}
                        <div class="flex flex-col md:flex-row gap-2 pt-4 border-t">
                            <button onclick="updateStatus(${order.id}, 'pendiente')" class="flex-1 py-2 px-4 bg-yellow-100 hover:bg-yellow-200 text-yellow-800 rounded-lg font-medium transition">Marcar Pendiente</button>
                            <button onclick="updateStatus(${order.id}, 'en-proceso')" class="flex-1 py-2 px-4 bg-blue-100 hover:bg-blue-200 text-blue-800 rounded-lg font-medium transition">En Proceso</button>
                            <button onclick="updateStatus(${order.id}, 'completado')" class="flex-1 py-2 px-4 bg-green-100 hover:bg-green-200 text-green-800 rounded-lg font-medium transition">Completar</button>
                        </div>
                    </div>
                </div>
            `;
        }

        function updateStats() {
            const stats = {
                pendiente: allOrders.filter(o => o.Estado === 'pendiente').length,
                proceso: allOrders.filter(o => o.Estado === 'en-proceso').length,
                completado: allOrders.filter(o => o.Estado === 'completado').length,
                total: allOrders.length
            };
            document.getElementById('stat-pendiente').textContent = stats.pendiente;
            document.getElementById('stat-proceso').textContent = stats.proceso;
            document.getElementById('stat-completado').textContent = stats.completado;
            document.getElementById('stat-total').textContent = stats.total;
        }

        function setFilter(filter) {
            currentFilter = filter;
            document.querySelectorAll('.filter-btn').forEach(btn => {
                btn.className = 'filter-btn px-4 py-2 rounded-lg font-medium transition bg-gray-200 text-gray-700 hover:bg-gray-300';
            });
            const activeBtn = document.getElementById(`filter-${filter}`);
            if (activeBtn) {
                const colors = {'all': 'bg-purple-600 text-white', 'pendiente': 'bg-yellow-600 text-white', 'en-proceso': 'bg-blue-600 text-white', 'completado': 'bg-green-600 text-white'};
                activeBtn.className = `filter-btn px-4 py-2 rounded-lg font-medium transition ${colors[filter]}`;
            }
            displayOrders();
        }

        function filterOrders() {
            displayOrders();
        }

        function openWhatsApp(phone, name) {
            const cleanPhone = phone.replace(/\D/g, '');
            const message = encodeURIComponent(`Hola ${name}, soy de Mensajería Barroso. Te contacto sobre tu pedido.`);
            window.open(`https://wa.me/506${cleanPhone}?text=${message}`, '_blank');
        }

        async function updateStatus(orderId, newStatus) {
            try {
                const url = `${SCRIPT_URL}?action=updateStatus&row=${orderId}&status=${newStatus}`;
                await fetch(url);
                const order = allOrders.find(o => o.id === orderId);
                if (order) order.Estado = newStatus;
                displayOrders();
                updateStats();
                alert('✅ Estado actualizado correctamente');
            } catch (error) {
                console.error('Error:', error);
                alert('❌ Error al actualizar el estado');
            }
        }
    </script>
</body>
</html>
