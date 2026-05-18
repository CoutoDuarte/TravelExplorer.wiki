CREATE TABLE FUNCIONARIO (idFuncionario int PRIMARY KEY,
						 nome varchar(50),
						email varchar(50),
						telefone int,
						salario float);

CREATE TABLE FUNCAO (idFuncao int PRIMARY KEY,
					nome varchar(50),
					descricao varchar(50));

CREATE TABLE FUNCIONARIO_FUNCAO(idFuncionario int REFERENCES FUNCIONARIO(idFuncionario),
								idFuncao int REFERENCES FUNCAO(idFuncao),
								PRIMARY KEY (idFuncionario, idFuncao));

CREATE TABLE PERMISSAO (idPermissao int PRIMARY KEY,
						nome varchar(50),
						descricao varchar(50));
						 
CREATE TABLE FUNCAO_PERMISSAO(idFuncao int REFERENCES FUNCAO(idFuncao),
							idPermissao int REFERENCES PERMISSAO(idPermissao),
							PRIMARY KEY (idFuncao, idPermissao));

CREATE TABLE CLIENTE(idCliente int PRIMARY KEY,
					nome varchar(50),
					email varchar(50),
					morada varchar(50),
					NIF int,
					telemovel int,
					data_nascimento date);

CREATE TABLE FUNCIONARIO_CLIENTE(idFuncionario int REFERENCES FUNCIONARIO(idFuncionario),
								idCliente int REFERENCES CLIENTE(idCliente),
								PRIMARY KEY (idFuncionario, idCliente));
								

CREATE TABLE RESERVA(idReserva int PRIMARY KEY,
					data_reserva date,
					total_pagar float,
					estado varchar(50),
					idCliente int REFERENCES CLIENTE(idCliente));

CREATE TABLE PAGAMENTO(idPagamento int PRIMARY KEY,
						valor float,
						metodo varchar(50),
						data_pagamento date,
						idCliente int REFERENCES CLIENTE(idCliente),
						idReserva int REFERENCES RESERVA(idReserva));

CREATE TABLE PACOTE(idPacote int PRIMARY KEY,
					descricao varchar(50),
					nome varchar(50),
					preco_base float,
					numero_pessoas_adultas int,
					numero_criancas int,
					idReserva int REFERENCES RESERVA(idReserva));

CREATE TABLE VIAGENS(idViagem int PRIMARY KEY,
					numero_bilhetes_adulto int,
					numero_bilhetes_crianca int,
					preco float,
					origem varchar(50),
					destino varchar(50),
					data_hora_partida DATETIME,
					data_hora_regresso DATETIME,
					descricao varchar(50),
					empresa varchar(50));

CREATE TABLE PACOTE_VIAGENS(idPacote int REFERENCES PACOTE(idPacote),
							idViagem int REFERENCES VIAGENS(idViagem),
							PRIMARY KEY (idPacote, idViagem));
							

CREATE TABLE ALOJAMENTO(idAlojamento int PRIMARY KEY,
						nome varchar(50),
						morada varchar(50),
						num_pessoas int,
						tipo_quarto varchar(50),
						tipo_estadia varchar(50),
						preco float);
						
CREATE TABLE PACOTE_ALOJAMENTO(idPacote int REFERENCES PACOTE(idPacote),
								idAlojamento int REFERENCES ALOJAMENTO(idAlojamento),
								PRIMARY KEY(idPacote, idAlojamento));

CREATE TABLE TRANSPORTE(idTransporte int PRIMARY KEY,
						empresa varchar(50),
						tipo varchar(50),
						origem varchar(50),
						destino varchar(50),
						data_hora_partida DATETIME,
						data_hora_chegada DATETIME,
						preco float,
						lugares int);

CREATE TABLE PACOTE_TRANSPORTE(idPacote int REFERENCES PACOTE(idPacote),
								idTransporte int REFERENCES TRANSPORTE(idTransporte),
								PRIMARY KEY (idPacote, idTransporte));

ALTER TABLE RESERVA
ADD idPacote int REFERENCES PACOTE(idPacote);

ALTER TABLE CLIENTE
ADD COLUMN password_hash VARCHAR(100) NOT NULL,
ADD UNIQUE KEY uq_cliente_email (email);

ALTER TABLE FUNCIONARIO
ADD COLUMN password_hash VARCHAR(100) NOT NULL,
ADD UNIQUE KEY uq_funcionario_email (email);

CREATE TABLE CLIENTE_OFERTA_GUARDADA(idCliente int REFERENCES CLIENTE(idCliente),
									idPacote int REFERENCES PACOTE(idPacote),
									data_guardado DATETIME DEFAULT CURRENT_TIMESTAMP,
									PRIMARY KEY(idCliente, idPacote));

INSERT IGNORE INTO FUNCAO (idFuncao, nome, descricao) VALUES
(1, 'Administrador', 'Acesso total à plataforma'),
(2, 'Gestor', 'Gestão operacional da agência'),
(3, 'Consultor de Viagens', 'Gestão de clientes, reservas e comunicação'),
(4, 'Financeiro', 'Gestão financeira e pagamentos'),
(5, 'Marketing', 'Gestão de campanhas, ofertas e comunicação');

INSERT IGNORE INTO PERMISSAO (idPermissao, nome, descricao) VALUES
(1, 'STAFF_DASHBOARD', 'Aceder ao dashboard interno'),
(2, 'STAFF_RESERVATIONS', 'Gerir reservas'),
(3, 'STAFF_CLIENTS', 'Gerir clientes'),
(4, 'STAFF_OFFERS', 'Gerir pacotes e ofertas'),
(5, 'STAFF_PROMOTIONS', 'Gerir promoções'),
(6, 'STAFF_COMMUNICATION', 'Gerir comunicação com clientes'),
(7, 'STAFF_ADMIN', 'Aceder à área de administração'),
(8, 'STAFF_CREATE_USERS', 'Criar contas de funcionários'),
(9, 'STAFF_MANAGE_ROLES', 'Gerir funções e permissões'),
(10, 'STAFF_MANAGE_PAYMENTS', 'Gerir pagamentos');

INSERT IGNORE INTO FUNCAO_PERMISSAO(idFuncao, idPermissao) VALUES
(1, 1),
(1, 2),
(1, 3),
(1, 4),
(1, 5),
(1, 6),
(1, 7),
(1, 8),
(1, 9),
(1, 10),
(2, 1),
(2, 2),
(2, 3),
(2, 4),
(2, 5),
(2, 6),
(2, 10),
(3, 1),
(3, 2),
(3, 3),
(3, 6),
(4, 1),
(4, 2),
(4, 3),
(4, 10),
(5, 1),
(5, 4),
(5, 5),
(5, 6);

INSERT INTO FUNCIONARIO(idFuncionario, nome, email, telefone, salario, password_hash)
SELECT 1,
		'Administrador',
		'admin@travelexplorer.com',
		900000000,
		0,
		'HASH_GERADO_COM_BCRYPT'
WHERE NOT EXISTS (
	SELECT 1
	FROM FUNCIONARIO
	WHERE email = 'admin@travelexplorer.com'
);

INSERT IGNORE INTO FUNCIONARIO_FUNCAO(idFuncionario, idFuncao) VALUES
(1, 1);


CREATE TABLE PROMOCAO(idPromocao int PRIMARY KEY,
					titulo varchar(50),
					destino varchar(50),
					periodo_inicio date,
					periodo_fim date,
					condicao varchar(100),
					estado varchar(50),
					idPacote int REFERENCES PACOTE(idPacote));

CREATE TABLE COMUNICACAO(idComunicacao int PRIMARY KEY,
						titulo varchar(50),
						canal varchar(50),
						segmento varchar(50),
						data_comunicacao date,
						estado varchar(50),
						mensagem varchar(255),
						idCliente int REFERENCES CLIENTE(idCliente));

ALTER TABLE RESERVA
ADD COLUMN origem varchar(50) NULL,
ADD COLUMN destino varchar(50) NULL,
ADD COLUMN data_partida date NULL,
ADD COLUMN data_regresso date NULL,
ADD COLUMN adultos int DEFAULT 1,
ADD COLUMN criancas int DEFAULT 0,
ADD COLUMN titulo varchar(100) NULL;

ALTER TABLE PAGAMENTO
ADD COLUMN estado varchar(50) DEFAULT 'Pendente',
ADD COLUMN referencia varchar(100) NULL;

ALTER TABLE PACOTE
MODIFY nome varchar(100),
MODIFY descricao text;

ALTER TABLE ALOJAMENTO
MODIFY nome varchar(100),
MODIFY morada varchar(255),
MODIFY tipo_quarto varchar(100),
MODIFY tipo_estadia varchar(100);

CREATE TABLE DESTAQUE_PUBLICO(idDestaque int PRIMARY KEY AUTO_INCREMENT,
							titulo varchar(100) NOT NULL,
							subtitulo varchar(255),
							tipo varchar(50),
							destino varchar(100),
							ativo int DEFAULT 1,
							ordem int DEFAULT 0,
							idPacote int REFERENCES PACOTE(idPacote),
							created_at DATETIME DEFAULT CURRENT_TIMESTAMP);

ALTER TABLE PACOTE
ADD COLUMN tipo varchar(50) DEFAULT 'Pacote',
ADD COLUMN imagem_url varchar(255) NULL;

ALTER TABLE COMUNICACAO
ADD COLUMN resposta text NULL,
ADD COLUMN data_resposta datetime NULL,
ADD COLUMN idFuncionarioResposta int NULL,
ADD COLUMN idReserva int NULL;