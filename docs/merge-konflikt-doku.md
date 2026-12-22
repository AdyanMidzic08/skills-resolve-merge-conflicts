# Doku: Merge-Konflikt auflösen (Issue #1)

Übung: [GitHub Skills – Resolve Merge Conflicts](https://github.com/AdyanMidzic08/skills-resolve-merge-conflicts/issues/1)
Datum: 22.12.2026

## Was ist ein Merge-Konflikt?

Ein Merge-Konflikt entsteht, wenn auf zwei Branches **dieselbe Stelle in derselben Datei** verschieden geändert wurde. Git kann dann nicht selbst entscheiden, welche Version stimmt, und ein Mensch muss es auflösen.

Ausgangslage in dieser Übung:

- `main`: in `resume.md` unter *Leadership* wurde `- Built internal tools` hinzugefügt (Commit `2b249de`)
- `my-resume`: an derselben Stelle wurde `- Contributed to open source projects` hinzugefügt (Commit `af99f20`)

## Schritt 1: Pull Request erstellen

PR mit Base `main` und Compare `my-resume`, Titel „Resolve a merge conflict“:

```bash
gh pr create --base main --head my-resume --title "Resolve a merge conflict"
```

Ergebnis: [PR #2](https://github.com/AdyanMidzic08/skills-resolve-merge-conflicts/pull/2). GitHub meldet: *This branch has conflicts that must be resolved*.

## Schritt 2: Konflikt auflösen

Es gibt 3 Möglichkeiten:

1. Version vom Base-Branch (`main`) nehmen
2. Version vom Compare-Branch (`my-resume`) nehmen
3. Beide Änderungen von Hand kombinieren

Statt im Web-Editor habe ich es über die Kommandozeile gemacht. Dabei wird `main` in `my-resume` gemergt (ein „Reverse Merge“):

```bash
git checkout -B my-resume origin/my-resume
git merge origin/main        # -> CONFLICT (content): Merge conflict in resume.md
```

So sieht der Konflikt in `resume.md` aus:

```txt
<<<<<<< HEAD
- Contributed to open source projects
=======
- Built internal tools
>>>>>>> origin/main
```

- zwischen `<<<<<<<` und `=======` steht die eigene Version (`my-resume`)
- zwischen `=======` und `>>>>>>>` steht die Version von `main`

Laut Anleitung wird die Version von `my-resume` behalten und die Konfliktmarker werden entfernt:

```bash
git checkout --ours resume.md   # Version von my-resume nehmen
git add resume.md
git commit --no-edit            # Merge-Commit ae0c3ef
git push origin my-resume
```

Danach steht in `resume.md` nur noch:

```txt
- Contributed to open source projects
```

Der PR war danach wieder **mergeable**.

## Schritt 3: Pull Request mergen

```bash
gh pr merge 2 --merge
```

PR #2 ist gemergt (Merge-Commit `a207399` auf `main`).

## Ablauf als Grafik

```mermaid
gitGraph
    commit id: "Initial commit"
    branch my-resume
    checkout my-resume
    commit id: "Add open source experience"
    checkout main
    commit id: "Start exercise"
    commit id: "Add internal experience"
    checkout my-resume
    merge main id: "Konflikt aufgelöst"
    checkout main
    merge my-resume id: "PR #2 gemergt"
```

## Anmerkung

Der GitHub-Actions-Bot („Mona“), der die nächsten Schritte im Issue posten sollte, ist mit `startup_failure` abgebrochen. Deshalb kamen im Issue keine neuen Kommentare. Die Schritte habe ich nach den Anleitungen in `.github/steps/` erledigt.

## Merksätze

- Konflikte entstehen nur, wenn **dieselben Zeilen** auf beiden Branches geändert wurden.
- Die Marker `<<<<<<<`, `=======` und `>>>>>>>` müssen vor dem Commit **alle** entfernt sein.
- Den Konflikt zuerst im Feature-Branch lösen (Reverse Merge), dann den PR in `main` mergen.
