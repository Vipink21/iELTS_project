# Graph Report - ielts-project  (2026-12-07)

## Corpus Check
- 203 files · ~76,480 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 19 file(s) not represented in the graph (top: (none) 16, .example 1, .ico 1)

## Summary
- 804 nodes · 1248 edges · 144 communities (19 shown, 125 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 6 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21
- Community 22
- Community 23
- Community 24
- Community 26
- Community 27
- Community 28
- Community 29
- Community 30
- Community 31
- Community 32
- Community 33
- Community 34
- Community 35
- Community 37
- Community 38
- Community 39
- Community 40
- Community 41
- Community 43
- Community 44
- Community 45
- Community 46
- Community 47
- Community 48
- Community 49
- Community 50
- Community 51
- Community 52
- Community 53
- Community 54
- Community 55
- Community 56
- Community 57
- Community 58
- Community 59
- Community 60
- Community 61
- Community 62
- Community 63
- Community 64
- Community 65
- Community 66
- Community 67
- Community 68
- Community 71
- Community 72
- Community 73
- Community 75
- Community 76
- Community 77
- Community 78
- Community 79
- Community 80
- Community 81
- Community 82
- Community 83
- Community 84
- Community 85
- Community 86
- Community 87
- Community 88
- Community 89
- Community 90
- Community 91
- Community 92
- Community 93
- Community 94
- Community 95
- Community 96
- Community 97
- Community 98
- Community 99
- Community 100
- Community 101
- Community 102
- Community 103
- Community 104
- Community 105
- Community 106
- Community 107
- Community 108
- Community 109
- Community 110
- Community 111
- Community 112
- Community 113
- Community 114
- Community 115
- Community 116
- Community 117
- Community 118
- Community 119
- Community 120
- Community 121
- Community 122
- Community 123
- Community 124
- Community 125
- Community 126

## God Nodes (most connected - your core abstractions)
1. `Controller` - 46 edges
2. `Category` - 21 edges
3. `ListeningTestController` - 19 edges
4. `Level` - 19 edges
5. `Test` - 19 edges
6. `TestType` - 17 edges
7. `WritingTest` - 17 edges
8. `ListeningTest` - 16 edges
9. `QuestionGroup` - 15 edges
10. `MockTestController` - 13 edges

## Surprising Connections (you probably didn't know these)
- `CategoryController` --inherits--> `Controller`  [EXTRACTED]
  app/Http/Controllers/Admin/CategoryController.php → app/Http/Controllers/Controller.php
- `IeltsImportController` --inherits--> `Controller`  [EXTRACTED]
  app/Http/Controllers/Admin/IeltsImportController.php → app/Http/Controllers/Controller.php
- `LevelController` --inherits--> `Controller`  [EXTRACTED]
  app/Http/Controllers/Admin/LevelController.php → app/Http/Controllers/Controller.php
- `ListeningTestController` --inherits--> `Controller`  [EXTRACTED]
  app/Http/Controllers/Admin/ListeningTestController.php → app/Http/Controllers/Controller.php
- `ModuleSetController` --inherits--> `Controller`  [EXTRACTED]
  app/Http/Controllers/Admin/ModuleSetController.php → app/Http/Controllers/Controller.php

## Import Cycles
- None detected.

## Communities (144 total, 125 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.06
Nodes (4): CategoryController, TestController, Category, Test

### Community 1 - "Community 1"
Cohesion: 0.07
Nodes (8): ExamTiming, ListeningAttempt, Setting, SpeakingPart, SpeakingQuestion, TestAttempt, WritingAttempt, WritingTask

### Community 2 - "Community 2"
Cohesion: 0.10
Nodes (5): IeltsImportController, WritingImportController, IeltsParserService, SpeakingParserService, WritingParserService

### Community 3 - "Community 3"
Cohesion: 0.12
Nodes (12): {closure#1}(), {closure#2}(), {closure#3}(), {closure#1}(), {closure#2}(), {closure#3}(), {closure#4}(), {closure#1}() (+4 more)

### Community 4 - "Community 4"
Cohesion: 0.12
Nodes (19): devDependencies, axios@^1.11.0, concurrently@^9.0.1, laravel-vite-plugin@^2.0.0, tailwindcss@^4.0.0, @tailwindcss/vite@^4.0.0, vite@^7.0.7, private (+11 more)

### Community 6 - "Community 6"
Cohesion: 0.16
Nodes (6): CategorySeeder, DatabaseSeeder, LevelSeeder, QuestionSeeder, StudentSeeder, TestTypeSeeder

### Community 13 - "Community 13"
Cohesion: 0.15
Nodes (3): {closure#1}(), {closure#1}(), {closure#1}()

### Community 14 - "Community 14"
Cohesion: 0.15
Nodes (3): {closure#1}(), {closure#1}(), {closure#1}()

### Community 15 - "Community 15"
Cohesion: 0.21
Nodes (4): DashboardController, ExamTimingController, SettingController, Controller

### Community 23 - "Community 23"
Cohesion: 0.20
Nodes (3): {closure#1}(), {closure#1}(), {closure#2}()

### Community 26 - "Community 26"
Cohesion: 0.22
Nodes (8): description, keywords, license, minimum-stability, name, prefer-stable, $schema, type

### Community 27 - "Community 27"
Cohesion: 0.22
Nodes (9): require-dev, fakerphp/faker, laravel/pail, laravel/pint, laravel/sail, mockery/mockery, nunomaduro/collision, pestphp/pest (+1 more)

### Community 28 - "Community 28"
Cohesion: 0.22
Nodes (9): scripts, dev, post-autoload-dump, post-create-project-cmd, post-root-package-install, post-update-cmd, pre-package-uninstall, setup (+1 more)

### Community 31 - "Community 31"
Cohesion: 0.29
Nodes (7): pestphp/pest-plugin, php-http/discovery, config, allow-plugins, optimize-autoloader, preferred-install, sort-packages

### Community 32 - "Community 32"
Cohesion: 0.29
Nodes (7): require, barryvdh/laravel-dompdf, laravel/framework, laravel/tinker, php, phpoffice/phpword, smalot/pdfparser

### Community 38 - "Community 38"
Cohesion: 0.33
Nodes (3): {closure#1}(), {closure#2}(), {closure#3}()

### Community 41 - "Community 41"
Cohesion: 0.40
Nodes (5): autoload, psr-4, App\\, Database\\Factories\\, Database\\Seeders\\

### Community 71 - "Community 71"
Cohesion: 0.67
Nodes (3): autoload-dev, psr-4, Tests\\

### Community 72 - "Community 72"
Cohesion: 0.67
Nodes (3): extra, laravel, dont-discover

## Knowledge Gaps
- **52 isolated node(s):** `layouts.admin`, `layouts.admin`, `layouts.admin`, `layouts.admin`, `layouts.admin` (+47 more)
  These have ≤1 connection - possible missing edges. (Counts symbols only; 395 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **125 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Controller` connect `Community 15` to `Community 0`, `Community 1`, `Community 2`, `Community 5`, `Community 7`, `Community 8`, `Community 9`, `Community 10`, `Community 12`, `Community 16`, `Community 17`, `Community 18`, `Community 19`, `Community 21`, `Community 22`, `Community 24`, `Community 34`, `Community 35`, `Community 36`, `Community 39`?**
  _High betweenness centrality (0.050) - this node is a cross-community bridge._
- **What connects `layouts.admin`, `layouts.admin`, `layouts.admin` to the rest of the system?**
  _52 weakly-connected nodes found - possible missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.06025641025641026 - nodes in this community are weakly interconnected._
- **Why does `User` connect `Community 29` to `Community 1`, `Community 6`, `Community 33`?**
  _High betweenness centrality (0.027) - this node is a cross-community bridge._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.07396870554765292 - nodes in this community are weakly interconnected._
- **Why does `WritingTest` connect `Community 12` to `Community 0`, `Community 1`, `Community 36`, `Community 10`, `Community 24`, `Community 25`?**
  _High betweenness centrality (0.018) - this node is a cross-community bridge._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.09803921568627451 - nodes in this community are weakly interconnected._