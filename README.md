# Web-site
<!DOCTYPE html>
<html lang="pt-AO">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Escola Técnica Félix Manuel — Página Principal</title>
  <style>
    body { font-family: Arial, Helvetica, sans-serif; line-height: 1.45; margin: 0; padding: 0; }
    header, nav, main, footer, section, article, aside { display: block; }
    nav a { margin-right: 12px; text-decoration: none; }
    .container { width: 94%; max-width: 1100px; margin: 0 auto; padding: 16px; }
    .hero { padding: 24px 16px; border-radius: 8px; }
    .cards { display: flex; gap: 12px; flex-wrap: wrap; }
    .card { flex: 1 1 280px; padding: 10px; border-radius: 6px; background:#fff; }
    table { border-collapse: collapse; width: 100%; }
    table td, table th { border: 1px solid #999; padding: 8px; }
    footer { font-size: 0.9rem; padding: 12px 0; text-align: center; }
  </style>
</head>
<body style="background-color:#f6f7fb; color:#222;" id="top">

<header style="background-image: url('https://via.placeholder.com/1400x300?text=Escola+T%C3%A9cnica+F%C3%A9lix+Manuel'); background-size: cover; background-position: center;">
  <div class="container">
    <h1 style="color: white; text-shadow: 1px 1px 2px rgba(0,0,0,0.6);">Escola Técnica Félix Manuel</h1>
    <p style="color: white; margin-top: -6px;">Formação técnica para jovens angolanos — prática, ética e futuro.</p>

    <nav aria-label="Navegação principal" style="margin-top:12px;">
      <a href="#sobre">Sobre</a>
      <a href="#cursos">Cursos</a>
      <a href="#horarios">Horários</a>
      <a href="#inscricao">Inscrição</a>
      <a href="#contacto">Contacto</a>
    </nav>
  </div>
</header>

<main class="container">

  <section id="sobre" class="hero" style="background-color:#ffffff; margin-top:16px;">
    <article>
      <h2>Sobre a Escola</h2>
      <p>A <strong>Escola Técnica Félix Manuel</strong> é uma instituição criada por Félix Manuel Filipe, estudante do IMCL. A missão é formar jovens angolanos em áreas técnicas como Informática, Eletricidade e Gestão.</p>
      <p>Localização: <em>Cazenga, Luanda</em>.</p>

      <img src="https://via.placeholder.com/640x360?text=Aula+Pr%C3%A1tica" alt="Alunos em aula prática" width="640" style="float:right; margin-left:12px;">

      <p>Os cursos combinam teoria e prática, com oficinas e projetos reais.</p>
    </article>
  </section>

  <section id="cursos" style="margin-top:18px;">
    <h2>Cursos Oferecidos</h2>
    <div class="cards">

      <div class="card">
        <h3>Informática</h3>
        <ul>
          <li>Introdução à informática</li>
          <li>Programação (HTML, CSS, JS) — básico</li>
          <li>Manutenção de Hardware</li>
          <li>Projeto prático:
            <ol>
              <li>Montagem de PC</li>
              <li>Instalação de sistema</li>
              <li>Criação de página web simples</li>
            </ol>
          </li>
        </ul>
      </div>

      <div class="card">
        <h3>Eletricidade</h3>
        <ul>
          <li>Fundamentos de eletricidade</li>
          <li>Instalações residenciais</li>
          <li>Segurança no trabalho</li>
        </ul>
      </div>

      <div class="card">
        <h3>Gestão e Empreendedorismo</h3>
        <dl>
          <dt>Objetivo</dt>
          <dd>Preparar jovens para gerir pequenos negócios.</dd>
          <dt>Conteúdo</dt>
          <dd>Finanças básicas, marketing local, planos de negócios.</dd>
        </dl>
      </div>

    </div>
  </section>


  <section id="horarios" style="margin-top:18px; background:#fff; padding:12px; border-radius:6px;">
    <h2>Horários</h2>
    <p>Tabela semanal de exemplo:</p>

    <table>
      <caption>Grade semanal (amostra)</caption>
      <thead>
        <tr>
          <th>Dia</th>
          <th>08:00 - 10:00</th>
          <th>10:30 - 12:30</th>
          <th>14:00 - 16:00</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Segunda</td>
          <td>Informática — Sala A</td>
          <td>Eletricidade — Oficina 1</td>
          <td rowspan="2">Atividades Práticas</td>
        </tr>
        <tr>
          <td>Terça</td>
          <td>Gestão — Sala B</td>
          <td>Informática — Laboratório</td>
        </tr>
        <tr>
          <td>Quarta</td>
          <td>Eletricidade — Oficina 1</td>
          <td>Gestão — Sala B</td>
          <td>Manutenção & Suporte</td>
        </tr>
        <tr>
          <td>Quinta</td>
          <td colspan="2">Laboratório aberto (08:00 - 12:30)</td>
          <td>Workshops</td>
        </tr>
        <tr>
          <td>Sexta</td>
          <td>Revisões</td>
          <td>Projetos</td>
          <td>Encerramento</td>
        </tr>
      </tbody>
    </table>
  </section>


  <section id="inscricao" style="margin-top:18px;">
    <h2>Inscrição</h2>
    <form action="#" method="post">
      <fieldset>
        <legend>Dados Pessoais</legend>

        <label for="nome">Nome completo:</label><br>
        <input type="text" id="nome" name="nome" required><br><br>

        <label for="email">Email:</label><br>
        <input type="email" id="email" name="email" required><br><br>

        <label for="curso">Curso:</label><br>
        <select id="curso" name="curso">
          <option value="informatica">Informática</option>
          <option value="eletricidade">Eletricidade</option>
          <option value="gestao">Gestão</option>
        </select><br><br>

        <label>Turno:</label><br>
        <input type="radio" id="manha" name="turno" value="manha" checked>
        <label for="manha">Manhã</label>
        <input type="radio" id="tarde" name="turno" value="tarde">
        <label for="tarde">Tarde</label><br><br>

        <label for="bio">Apresentação:</label><br>
        <textarea id="bio" name="bio" rows="4" maxlength="300"></textarea><br><br>

        <label for="ficheiro">Anexar ficheiro:</label><br>
        <input type="file" id="ficheiro" name="ficheiro" accept=".pdf,.jpg,.png"><br><br>

        <button type="submit">Enviar</button>
      </fieldset>
    </form>
  </section>


  <aside style="margin-top:18px; background:#fff; padding:12px; border-radius:6px;">
    <h3>Recursos & Links</h3>
    <ul>
      <li>Material de apoio: <a href="https://github.com/felixmanuelfilipe77/P-gina.git" target="_blank" rel="noopener">Guia do aluno</a></li>
      <li>Email: <a href="mailto:felixmanuelfilipe77@gmail.com">felixmanuelfilipe77@gmail.com</a></li>
      <li>Mapa: <a href="https://maps.example.com" target="_blank">Ver no mapa</a></li>
    </ul>
  </aside>


  <section id="contacto" style="margin-top:18px;">
    <h2>Contacto</h2>
    <p>Telefone: <strong>+244 921 779 472</strong></p>
    <p>Endereço: Cazenga, Zona 18</p>

    <h3>Formas rápidas</h
