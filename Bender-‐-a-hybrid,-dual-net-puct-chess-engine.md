**Note:** the code is handwritten. Local AI (first qwen3.6-35B-A3B now Inkling 2 Mini) is used for code reviews.

# bender

**bender** is a closed-source UCI chess engine for the CPU, written in C. It is a
hybrid PUCT engine: an AlphaZero-style tree search guided by
residual (SE-ResNet) networks, with a light tactical assistant that helps the
policy see forcing lines.

## At a glance

- **Search:** PUCT (policy + value, visit-based selection)
- **Hardware:** CPU only; no GPU or BLAS required
- **Language:** C
- **Nets:** two lc0-style residual (SE-ResNet) networks, embedded in the binary
- **Interface:** UCI; single- or multi-threaded search
- **Builds:** Linux and Windows, including AVX2-optimised binaries

## Design

### PUCT first

The tree is a PUCT search. The policy proposes moves, the value head evaluates
positions, and visit counts decide where to look next. bender keeps that loop
simple and spends its effort on making each visit both useful and cheap on a
CPU.

### Two networks, two jobs

| network | role |
|---|---|
| **meangirl-9** | the main net: evaluates the bulk of the tree |
| **badgyal-9** | sharper evaluations close to the root |

Both are lc0-style residual (SE-ResNet) policy/value networks. Running a large
network at every leaf is wasteful on a CPU. bender uses the fast network for
most of the search and reserves the larger network for the top of the tree,
where the priors have the greatest influence on how the search develops.

### A tactical assist

bender also runs a shallow, depth-limited alpha-beta search with a hand-crafted
evaluation. It is not a second search and it does not choose the move: its job
is to **massage the policy priors in tactical positions**, so forcing moves and
short tactical resources are considered early. PUCT remains the only search
that selects a move and the only authority on terminal positions.

### Built for the CPU

The engine is optimised around the realities of CPU search: bitboard move
generation, compact tree storage, evaluation caching, tree reuse between moves,
and batched network evaluation. The result is an engine that plays well on
ordinary hardware without a GPU.

## Using bender

bender speaks UCI. Both networks are embedded in the binary, so there are no
weight files to download or paths to configure.

```text
uci
isready
position startpos
go movetime 1000
```

The thread count and a small set of search controls are exposed as UCI options;
the defaults are tuned for normal play.

## Availability

bender is **closed source**. Prebuilt Linux and Windows binaries (including
AVX2 builds) are available from the
[bender-release downloads](https://github.com/dkappe/bender-release/tree/main/bin);
there is no source distribution.


***

# bender

**bender** ist eine Closed-Source-UCI-Schach-Engine für die CPU, geschrieben in C. Sie
ist eine hybride PUCT-Engine: eine Baumsuche im Stil von AlphaZero, gesteuert von
Residual-Netzen (SE-ResNet), mit einem leichtgewichtigen taktischen Assistenten, der
der Policy hilft, forcierende Varianten zu erkennen.

## Auf einen Blick

- **Suche:** PUCT (Policy + Value, besuchsbasierte Auswahl)
- **Hardware:** nur CPU; keine GPU und kein BLAS erforderlich
- **Sprache:** C
- **Netze:** zwei Residual-Netze (SE-ResNet) im lc0-Stil, eingebettet in die Binärdatei
- **Schnittstelle:** UCI; Suche mit einem oder mehreren Threads
- **Builds:** Linux und Windows, einschließlich AVX2-optimierter Binärdateien

## Design

### PUCT zuerst

Der Baum ist eine PUCT-Suche. Die Policy schlägt Züge vor, der Value-Head bewertet
Stellungen, und die Besuchszahlen entscheiden, wo als Nächstes gesucht wird. bender
hält diese Schleife einfach und konzentriert sich darauf, jeden Besuch auf einer CPU
sowohl nützlich als auch günstig zu machen.

### Zwei Netze, zwei Aufgaben

| Netz | Rolle |
|---|---|
| **meangirl-9** | das Hauptnetz: bewertet den Großteil des Baums |
| **badgyal-9** | schärfere Bewertungen nahe der Wurzel |

Beide sind Policy/Value-Residual-Netze (SE-ResNet) im lc0-Stil. Ein großes Netz an
jedem Blatt auszuführen ist auf einer CPU verschwenderisch. bender verwendet das
schnelle Netz für den Großteil der Suche und reserviert das größere Netz für die
Spitze des Baums, wo die Priors den größten Einfluss darauf haben, wie sich die
Suche entwickelt.

### Taktische Unterstützung

bender führt außerdem eine flache, tiefenbegrenzte Alpha-Beta-Suche mit einer
handgefertigten Bewertungsfunktion aus. Sie ist keine zweite Suche und wählt nicht
den Zug: Ihre Aufgabe ist es, **die Policy-Priors in taktischen Stellungen
anzupassen**, damit forcierende Züge und kurze taktische Ressourcen frühzeitig
berücksichtigt werden. PUCT bleibt die einzige Suche, die einen Zug auswählt, und
die einzige maßgebliche Instanz für Endstellungen.

### Für die CPU gebaut

Die Engine ist auf die Gegebenheiten der CPU-Suche hin optimiert:
Bitboard-Zuggenerierung, kompakte Baumspeicherung, Caching von Bewertungen,
Wiederverwendung des Baums zwischen Zügen und gebündelte (gebatchte)
Netzbewertung. Das Ergebnis ist eine Engine, die auf gewöhnlicher Hardware ohne GPU
stark spielt.

## bender verwenden

bender spricht UCI. Beide Netze sind in die Binärdatei eingebettet, daher müssen
keine Gewichtsdateien heruntergeladen oder Pfade konfiguriert werden.

```text
uci
isready
position startpos
go movetime 1000
```

Die Thread-Anzahl und eine kleine Auswahl an Suchparametern stehen als UCI-Optionen
zur Verfügung; die Standardwerte sind für normales Spiel abgestimmt.

## Verfügbarkeit

bender ist **Closed Source**. Vorkompilierte Binärdateien für Linux und Windows
(einschließlich AVX2-Builds) sind über die
[bender-release-Downloads](https://github.com/dkappe/bender-release/tree/main/bin)
erhältlich; eine Quellcode-Distribution gibt es nicht.
