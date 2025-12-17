# Clone-do-BuzzFeed-com-Angular
 Criando um Clone do BuzzFeed com Angular
Criando um Clone do BuzzFeed com Angular
🎯 Objetivo

Criar uma plataforma estilo BuzzFeed com:

Posts dinâmicos

Quizzes interativos

Categorias

Sistema de likes

Página de resultado para perguntas

Painel de administração (opcional)

🧱 Estrutura do Projeto Angular
buzzfeed-clone/
│
├─ src/
│  ├─ app/
│  │  ├─ components/
│  │  │  ├─ home/
│  │  │  ├─ quiz/
│  │  │  ├─ article/
│  │  │  ├─ navbar/
│  │  ├─ pages/
│  │  │  ├─ home-page/
│  │  │  ├─ quiz-page/
│  │  │  ├─ article-page/
│  │  ├─ services/
│  │  │  ├─ quiz.service.ts
│  │  │  ├─ articles.service.ts
│  │  ├─ models/
│  │  │  ├─ quiz.model.ts
│  │  │  ├─ article.model.ts
│  │  ├─ app-routing.module.ts
│  │  ├─ app.module.ts

🪄 Funcionalidades que vamos implementar
✔ Home com feed de artigos
✔ Visualizar post completo
✔ Sistema de quizzes
✔ Resultados automáticos
✔ Likes e comentários
✔ Compartilhamento social
📌 Passo 1 — Criar Projeto Angular
ng new buzzfeed-clone
cd buzzfeed-clone
ng serve

📌 Passo 2 — Criar Models
quiz.model.ts
export interface Quiz {
  id: number;
  title: string;
  questions: Question[];
}

export interface Question {
  question: string;
  answers: Answer[];
}

export interface Answer {
  text: string;
  score: number;
}

📌 Passo 3 — Criar Serviço de Quiz
quiz.service.ts
import { Injectable } from '@angular/core';
import { Quiz } from '../models/quiz.model';

@Injectable({
  providedIn: 'root'
})
export class QuizService {

  private quizzes: Quiz[] = [
    {
      id: 1,
      title: "Qual herói da Marvel você seria?",
      questions: [
        {
          question: "Qual sua maior qualidade?",
          answers: [
            { text: "Inteligência", score: 20 },
            { text: "Força", score: 50 },
            { text: "Velocidade", score: 30 }
          ]
        }
      ]
    }
  ];

  getAllQuizzes() {
    return this.quizzes;
  }

  getQuizById(id: number) {
    return this.quizzes.find(q => q.id === id);
  }
}

📌 Passo 4 — Criar Página de Quiz
quiz-page.component.ts
import { Component } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { QuizService } from '../../services/quiz.service';

@Component({
  selector: 'app-quiz-page',
  templateUrl: './quiz.html',
})
export class QuizPageComponent {
  
  quiz: any;
  currentQuestion = 0;
  total = 0;
  result = false;

  constructor(
    private route: ActivatedRoute,
    private quizService: QuizService
  ) {}

  ngOnInit() {
    const id = Number(this.route.snapshot.paramMap.get('id'));
    this.quiz = this.quizService.getQuizById(id);
  }

  choose(answer: any) {
    this.total += answer.score;
    this.currentQuestion++;

    if (this.currentQuestion === this.quiz.questions.length) {
      this.result = true;
    }
  }
}

📌 Passo 5 — HTML do Quiz
quiz.html
<div *ngIf="!result">
  <h2>{{ quiz.title }}</h2>

  <h3>{{ quiz.questions[currentQuestion].question }}</h3>

  <button *ngFor="let a of quiz.questions[currentQuestion].answers"
          (click)="choose(a)">
      {{ a.text }}
  </button>
</div>

<div *ngIf="result">
  <h2>Resultado: </h2>
  <h3>Pontuação total: {{ total }}</h3>
</div>

📌 Passo 6 — Roteamento
app-routing.module.ts
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { QuizPageComponent } from './pages/quiz-page/quiz-page.component';

const routes: Routes = [
  { path: 'quiz/:id', component: QuizPageComponent }
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule {}

📌 Passo 7 — Página Home
Exibe quizzes e artigos
quizzes = this.quizService.getAllQuizzes();

🎨 Design Estilo BuzzFeed

UI colorida

Cards grandes

Tipografia divertida

Modo escuro

Use Angular Material:

ng add @angular/material

🧠 Banco de Dados recomendado
Fácil:

Firebase

JSON server

Profissional:

Spring Boot + MySQL

NestJS + MongoDB

🔥 Extensões que pode adicionar
Feature	Descrição
login	firebase auth
ranking	usuários top
comentários	estilo rede social
tags	categorizar artigos
painel admin	criar quizzes pelo browser
