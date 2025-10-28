# Querys-do-meu-querido-SQL
esse repositório tem todas as minhas querys feitas durante minha trajetória 
drop table if exists #teste


declare @month int
declare @nome_mes varchar(20)

set @month = (month(getdate())-1)

set @nome_mes = (
case when @month = '1' then 'Janeiro'
when @month = '2' then 'Fevereiro'
when @month = '3' then 'Mar�o'
when @month = '4' then 'Abril'
when @month = '5' then 'Maio'
when @month = '6' then 'Junho'
when @month = '7' then 'Julho'
when @month = '8' then 'Agosto'
when @month = '9' then 'Setembro'
when @month = '10' then 'Outubro'
when @month = '11' then 'Novembro'
when @month = '12' then 'Dezembro'
end
)

declare @data		date = '2023-08-01'
declare @data2		date = '2023-09-01'

select id
into #teste
from Transacao
where dthr_server >= @data
and dthr_server < @data2


insert into dash_bi..dash_mes_hara
select 'Aprovadas',
	count (*) as Total,b.nome, 
	case when tipo_transacao = '01' 
	then 'Cr�dito'
	when tipo_transacao = '02'
	then 'D�bito' 
	when tipo_transacao= '00' 
	then 'pr�-pago' end produto ,
	@nome_mes as mes
	from #teste a 
	inner join transacao  t with(index(PK_Transacao_New)) on a.id = t.id
	inner join bandeira b on b.id = t.bandeira
	where T.MTI = '0200'
	AND T.RESPOSTA = '00'
	group by b.nome,tipo_transacao 
	-----------------------------
	-----------------------------
	insert into dash_bi..dash_mes_hara
	select 'Canceladas',
	count (*) as Total,b.nome,
	case when tipo_transacao = '01' 
	then 'Cr�dito'
	when tipo_transacao = '02'
		then 'D�bito' 
	when tipo_transacao= '00' 
	then 'pr�-pago' 								   
	end produto, 
	@nome_mes as mes
	from #teste a  
	inner join transacao  t with(index(PK_Transacao_New)) on a.id = t.id
	inner join bandeira b on b.id = t.bandeira
	where T.MTI = '0400'
	and t.resposta = '00'
	group by b.nome,tipo_transacao
---------------------------------------------
---------------------------------------------

	insert into dash_bi..dash_mes_hara
	select 'Desfazimento',
	count (*) as Total,b.nome,
	case when tipo_transacao = '01' 
	then 'Cr�dito'
	when tipo_transacao = '02'
	then 'D�bito' 
	when tipo_transacao= '00' 
	then 'pr�-pago' 								   
	end produto, 
    @nome_mes as mes
	from #teste a 
	inner join transacao t on a.id = t.id
	inner join bandeira b on b.id = t.bandeira  
	where T.MTI = '0420'
	AND T.RESPOSTA = '00'
	group by b.nome,tipo_transacao
---------------------------------------------
---------------------------------------------

	insert into dash_bi..dash_mes_hara
	select 'Negadas',
	count (*) as Total,b.nome,
	case when tipo_transacao = '01' 
	then 'Cr�dito'
	when tipo_transacao = '02'
	then 'D�bito'
	when tipo_transacao= '00' 
	then 'pr�-pago' 								   
	end produto, 
    @nome_mes as mes
	from #teste a 
	inner join transacao t on a.id = t.id
	inner join bandeira b on b.id = t.bandeira
	where T.MTI = '0200'
	AND T.RESPOSTA <> '00'
	group by b.nome,tipo_transacao
