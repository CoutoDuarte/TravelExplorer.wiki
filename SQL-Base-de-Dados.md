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
ADD password_hash VARCHAR(100) NOT NULL
CONSTRAINT DF_CLIENTE_password_hash DEFAULT '';

ALTER TABLE CLIENTE
ADD CONSTRAINT uq_cliente_email UNIQUE (email);

ALTER TABLE FUNCIONARIO
ADD password_hash VARCHAR(100) NOT NULL
CONSTRAINT DF_FUNCIONARIO_password_hash DEFAULT '';

ALTER TABLE FUNCIONARIO
ADD CONSTRAINT uq_funcionario_email UNIQUE (email);

CREATE TABLE CLIENTE_OFERTA_GUARDADA(idCliente int REFERENCES CLIENTE(idCliente),
									idPacote int REFERENCES PACOTE(idPacote),
									data_guardado DATETIME DEFAULT CURRENT_TIMESTAMP,
									PRIMARY KEY(idCliente, idPacote));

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
ADD origem varchar(50) NULL,
	destino varchar(50) NULL,
	data_partida date NULL,
	data_regresso date NULL,
	adultos int DEFAULT 1,
	criancas int DEFAULT 0,
	titulo varchar(100) NULL;

ALTER TABLE PAGAMENTO
ADD estado varchar(50) DEFAULT 'Pendente',
	referencia varchar(100) NULL;

ALTER TABLE PACOTE
ALTER COLUMN nome varchar(100);

ALTER TABLE PACOTE
ALTER COLUMN descricao varchar(max);

ALTER TABLE ALOJAMENTO
ALTER COLUMN nome varchar(100);

ALTER TABLE ALOJAMENTO
ALTER COLUMN morada varchar(255);

ALTER TABLE ALOJAMENTO
ALTER COLUMN tipo_quarto varchar(100);

ALTER TABLE ALOJAMENTO
ALTER COLUMN tipo_estadia varchar(100);

CREATE TABLE DESTAQUE_PUBLICO(idDestaque int IDENTITY(1,1) PRIMARY KEY,
							titulo varchar(100) NOT NULL,
							subtitulo varchar(255),
							tipo varchar(50),
							destino varchar(100),
							ativo int DEFAULT 1,
							ordem int DEFAULT 0,
							idPacote int REFERENCES PACOTE(idPacote),
							created_at DATETIME DEFAULT CURRENT_TIMESTAMP);

ALTER TABLE PACOTE
ADD tipo varchar(50) DEFAULT 'Pacote',
	imagem_url varchar(255) NULL;

ALTER TABLE COMUNICACAO
ADD resposta varchar(max) NULL,
	data_resposta datetime NULL,
	idFuncionarioResposta int NULL,
	idReserva int NULL;