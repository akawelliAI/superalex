// ============================================================================
//  SUPER ALEX  -  A 2-Year Anniversary Adventure
//  A 16-bit style pixel-art platformer written in a single Dart file.
//
//  * 10 hand-crafted levels in 3 worlds (Sunny Meadow, Sunset Canyon,
//    Starlight Castle) + a heart-warming anniversary finale.
//  * Every sprite is drawn procedurally from pixel grids (no image assets).
//  * Every sound (sfx + chiptune music) is synthesized at runtime as WAV
//    bytes and played through `audioplayers` (BytesSource).
//
//  Sections:
//    1. Core / app shell
//    2. Pixel sprites
//    3. Arcade audio (chiptune synthesizer)
//    4. Level data & level builder
//    5. Game entities & engine (physics, AI, cutscene)
//    6. Rendering (backgrounds, tiles, sprites, HUD)
//    7. UI (title, controls, overlays, finale banner)
// ============================================================================

import 'dart:math' as math;
import 'dart:typed_data';
import 'dart:ui' as ui;

import 'package:audioplayers/audioplayers.dart'
    show AudioContextConfig, AudioContextConfigFocus, AudioPlayer, BytesSource, ReleaseMode;
import 'package:flutter/material.dart';
import 'package:flutter/scheduler.dart';
import 'package:flutter/services.dart';

// ---------------------------------------------------------------------------
// 1. CORE CONSTANTS + APP SHELL
// ---------------------------------------------------------------------------

const double kTile = 16.0; // size of one tile in logical game pixels
const int kRows = 15; // level height in tiles
const double kViewH = 240.0; // visible game height in game pixels (15 tiles)
const double kStep = 1.0 / 60.0; // fixed physics step
const int kGroundRow = 13; // first row of solid ground
const double kGroundY = 208.0; // y coordinate of ground surface (13 * 16)
const int kLevelCount = 10;

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await SystemChrome.setPreferredOrientations(<DeviceOrientation>[
    DeviceOrientation.landscapeLeft,
    DeviceOrientation.landscapeRight,
  ]);
  await SystemChrome.setEnabledSystemUIMode(SystemUiMode.immersiveSticky);
  runApp(const SuperAlexApp());
}

class SuperAlexApp extends StatelessWidget {
  const SuperAlexApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'SuperAlex',
      debugShowCheckedModeBanner: false,
      theme: ThemeData.dark(useMaterial3: true).copyWith(
        scaffoldBackgroundColor: Colors.black,
      ),
      home: const GameScreen(),
    );
  }
}

double clampD(double v, double lo, double hi) => v < lo ? lo : (v > hi ? hi : v);

/// Cheap deterministic pseudo random number from an integer seed (0..1).
double hash01(int n) {
  int x = (n * 374761393 + 668265263) & 0x7fffffff;
  x = ((x ^ (x >> 13)) * 1274126177) & 0x7fffffff;
  x = x ^ (x >> 16);
  return (x & 0xffff) / 65535.0;
}

// ---------------------------------------------------------------------------
// 2. PIXEL SPRITES
// ---------------------------------------------------------------------------

/// A sprite defined by rows of characters. Each character maps to a colour in
/// the palette ('.' and unknown characters are transparent). The sprite is
/// pre-rendered once into a [ui.Picture] using run-length merged rectangles.
class PixelSprite {
  final int w;
  final int h;
  final ui.Picture picture;

  PixelSprite._(this.w, this.h, this.picture);

  factory PixelSprite.build(
    List<String> rowsIn,
    Map<String, Color> palette, {
    int? minHeight,
  }) {
    final List<String> rows = List<String>.from(rowsIn);
    if (minHeight != null) {
      while (rows.length < minHeight) {
        rows.insert(0, '');
      }
    }
    int width = 0;
    for (final String r in rows) {
      width = math.max(width, r.length);
    }
    final ui.PictureRecorder rec = ui.PictureRecorder();
    final Canvas c = Canvas(rec);
    final Paint paint = Paint()..isAntiAlias = false;
    for (int y = 0; y < rows.length; y++) {
      final String row = rows[y];
      int x = 0;
      while (x < row.length) {
        final String ch = row[x];
        final Color? col = palette[ch];
        if (col == null) {
          x++;
          continue;
        }
        int e = x + 1;
        while (e < row.length && row[e] == ch) {
          e++;
        }
        paint.color = col;
        c.drawRect(Rect.fromLTWH(x.toDouble(), y.toDouble(), (e - x).toDouble(), 1), paint);
        x = e;
      }
    }
    return PixelSprite._(width, rows.length, rec.endRecording());
  }

  void draw(Canvas c, double x, double y, {bool flip = false, double scale = 1.0, bool flipY = false}) {
    c.save();
    final double tx = flip ? x + w * scale : x;
    final double ty = flipY ? y + h * scale : y;
    c.translate(tx, ty);
    c.scale(flip ? -scale : scale, flipY ? -scale : scale);
    c.drawPicture(picture);
    c.restore();
  }
}

const Map<String, Color> _alexPal = <String, Color>{
  'R': Color(0xFFE52521),
  'r': Color(0xFFA31512),
  'W': Color(0xFFFFFFFF),
  'K': Color(0xFF3A2416),
  'S': Color(0xFFF0B080),
  'T': Color(0xFFB88458),
  'M': Color(0xFF7A2A20),
  'B': Color(0xFF2F5FD0),
  'D': Color(0xFF1F3F9A),
  'G': Color(0xFFFFD23F),
  'N': Color(0xFF8A5524),
  'n': Color(0xFF5A3512),
};

const Map<String, Color> _princessPal = <String, Color>{
  'Y': Color(0xFFFFD23F),
  'y': Color(0xFFC8901C),
  'H': Color(0xFF7A4A2A),
  'h': Color(0xFF5A3218),
  'S': Color(0xFFF6C8A0),
  'W': Color(0xFFFFFFFF),
  'w': Color(0xFFD6DCF2),
  'E': Color(0xFF3A2416),
  'P': Color(0xFFE52521),
  'U': Color(0xFF2F7FE0),
  'M': Color(0xFFC0392B),
  'C': Color(0xFFF59A9A),
};

const Map<String, Color> _enemyPal = <String, Color>{
  'N': Color(0xFFA0522D),
  'n': Color(0xFF5A2E14),
  'S': Color(0xFFF0C890),
  'W': Color(0xFFFFFFFF),
  'K': Color(0xFF1A1A1A),
  'G': Color(0xFF2FAE3A),
  'g': Color(0xFF1B7A2A),
  'Y': Color(0xFFF5E6A8),
  'R': Color(0xFFD83A2A),
  'r': Color(0xFF8E1F14),
  'O': Color(0xFFF08A24),
  'o': Color(0xFFB85A10),
};

const Map<String, Color> _heartPal = <String, Color>{
  'R': Color(0xFFFF3B5C),
  'P': Color(0xFFFFB3C1),
  'D': Color(0xFFB01030),
};

// ---- Alex frames ----------------------------------------------------------
// 16 x 24 grid. Head (12 rows) + torso (6 rows) + legs (6 rows).

const List<String> _alexHead = <String>[
  '....RRRRRRRR....',
  '..RRRRRWWWRRRR..',
  '..RRRRWWRWWRRR..',
  '..RRRRWRRRWRRR..',
  '..RRRRWRWRWRRR..',
  '..RRRRRWWWRRRR..',
  '..RRRRrrrrrrrrrr',
  '..KKSSSSSSSSS...',
  '..KSSSSSSSKSSSS.',
  '..KSSSSSSSSSSSS.',
  '...TTTTTTMMTT...',
  '.....TTTTTTT....',
];

const List<String> _alexTorsoIdle = <String>[
  '..RRRBRRRRBRRR..',
  '..RRRGBBBBGRRR..',
  '..RRRBBDDBBRRR..',
  '..RRRBBBBBBRRR..',
  '..WWRBBBBBBRWW..',
  '..WW.BBBBBB.WW..',
];
const List<String> _alexTorsoRunA = <String>[
  '..RRRBRRRRBRRR..',
  '..RRRGBBBBGRRR..',
  '.RRRRBBDDBBRRRWW',
  '.WWRRBBBBBBR....',
  '....RBBBBBBR....',
  '.....BBBBBB.....',
];
const List<String> _alexTorsoRunB = <String>[
  '..RRRBRRRRBRRR..',
  '..RRRGBBBBGRRR..',
  '..RRRBBDDBBRRR..',
  '..WWRBBBBBBRRR..',
  '..WW.BBBBBBRWW..',
  '.....BBBBBB.WW..',
];
const List<String> _alexTorsoJump = <String>[
  '..RRRBRRRRBRRRWW',
  '..RRRGBBBBGRRR..',
  '..RRRBBDDBBRRR..',
  '.WWRRBBBBBBRR...',
  '....RBBBBBBR....',
  '.....BBBBBB.....',
];
const List<String> _alexTorsoCheer = <String>[
  'WWRRRBRRRRBRRRWW',
  '.RRRRGBBBBGRRRR.',
  '..RRRBBDDBBRRR..',
  '...RRBBBBBBRR...',
  '....RBBBBBBR....',
  '....BBBBBBBB....',
];

const List<String> _alexLegsIdle = <String>[
  '....BBBBBBBB....',
  '....BBBBBBBB....',
  '....BBB..BBB....',
  '....BBB..BBB....',
  '...NNNN..NNNNN..',
  '...nnnn..nnnnn..',
];
const List<String> _alexLegsRunA = <String>[
  '....BBBBBBBB....',
  '...BBBBB.BBBB...',
  '..BBBB....BBBB..',
  '..NNN......BBB..',
  '.NNNN.....NNNNN.',
  '.nnn......nnnnn.',
];
const List<String> _alexLegsRunB = <String>[
  '....BBBBBBBB....',
  '....BBBBBBBB....',
  '....BBBB.BBBB...',
  '....BBB...BBB...',
  '....NNN...NNNN..',
  '....nnn...nnnn..',
];
const List<String> _alexLegsRunC = <String>[
  '....BBBBBBBB....',
  '....BBBBBBBBB...',
  '...BBB....BBBB..',
  '...BBB.....BBB..',
  '..NNNN.....NNNN.',
  '..nnnn.....nnnn.',
];
const List<String> _alexLegsJump = <String>[
  '....BBBBBBBB....',
  '...BBBBB.BBBB...',
  '..BBBB....BBBBB.',
  '.NNN......NNNNN.',
  '.nnn......nnnnn.',
  '................',
];

List<String> _alexFrame(List<String> torso, List<String> legs) =>
    <String>[..._alexHead, ...torso, ...legs];

// ---- Princess -------------------------------------------------------------

const List<String> _princessA = <String>[
  '....Y..YY..Y....',
  '....YYYYYYYY....',
  '....YPYYUYPY....',
  '...HHHHHHHHHH...',
  '..HHHHSSSSHHHH..',
  '..HHHSSSSSSHHH..',
  '..HHSESSSSESHH..',
  '..HHSCSSSSCSHH..',
  '..HHSSSMMSSSHH..',
  '..HHHSSSSSSHHH..',
  '.HHHH.SSSS.HHHH.',
  '.HWWWWYSSYWWWWH.',
  '.HHWWWWWWWWWWHH.',
  '.HSYWWWWWWWWYSH.',
  '.HSWWWWYYWWWWSH.',
  '..SWWWYWWYWWWS..',
  '..WWWWYWWYWWWW..',
  '..WWWWWYYWWWWW..',
  '.WWWWWWWWWWWWWW.',
  '.WWWWWwWWwWWWWW.',
  'WWWWWWWWWWWWWWWW',
  'WWWwWWWWWWWWwWWW',
  'WWWWWWWWWWWWWWWW',
  'YYYYYYYYYYYYYYYY',
];

List<String> _princessWave(List<String> a) {
  final List<String> out = List<String>.from(a);
  for (int i = 8; i <= 12; i++) {
    out[i] = '${out[i].substring(0, 15)}S';
  }
  return out;
}

// ---- Enemies --------------------------------------------------------------

const List<String> _critterA = <String>[
  '......NNNN......',
  '....NNNNNNNN....',
  '...NNNNNNNNNN...',
  '..NNNNNNNNNNNN..',
  '..NNNNNNNNNNNN..',
  '.NNKNNNNNNNNKNN.',
  '.NNWWKNNNNKWWNN.',
  '.NNWWWNNNNWWWNN.',
  '.NNNNNNNNNNNNNN.',
  '..NNNNNNNNNNNN..',
  '....SSSSSSSS....',
  '...SSSSSSSSSS...',
  '...SSSSSSSSSS...',
  '..nnnnSSSSnnnn..',
  '..nnnn....nnnn..',
  '.nnnnn....nnnnn.',
];
const List<String> _critterB = <String>[
  '......NNNN......',
  '....NNNNNNNN....',
  '...NNNNNNNNNN...',
  '..NNNNNNNNNNNN..',
  '..NNNNNNNNNNNN..',
  '.NNKNNNNNNNNKNN.',
  '.NNWWKNNNNKWWNN.',
  '.NNWWWNNNNWWWNN.',
  '.NNNNNNNNNNNNNN.',
  '..NNNNNNNNNNNN..',
  '....SSSSSSSS....',
  '...SSSSSSSSSS...',
  '...SSSSSSSSSS...',
  '...nnnSSSSnnn...',
  '...nnn....nnn...',
  '...nnnn..nnnn...',
];
const List<String> _critterFlat = <String>[
  '..NNNNNNNNNNNN..',
  '.NNWKNNNNNNKWNN.',
  '.NNNNNNNNNNNNNN.',
  '..SSSSSSSSSSSS..',
  '.nnnnn....nnnnn.',
];

const List<String> _turtleA = <String>[
  '.........SSSS...',
  '........SSSSSS..',
  '........SSWKSS..',
  '........SSSSSSS.',
  '........SSSSSS..',
  '....GGGGGGSSS...',
  '..GGGGggGGGGG...',
  '.GGgGGggGGgGGG..',
  '.GGGGGggGGGGGG..',
  '.GGgGGGGGGgGGG..',
  '.GGGGGggGGGGGG..',
  '.YYYYYYYYYYYYY..',
  '..YYYYYYYYYYY...',
  '..SSSS....SSSS..',
  '..SSSS....SSSS..',
];
const List<String> _turtleB = <String>[
  '.........SSSS...',
  '........SSSSSS..',
  '........SSWKSS..',
  '........SSSSSSS.',
  '........SSSSSS..',
  '....GGGGGGSSS...',
  '..GGGGggGGGGG...',
  '.GGgGGggGGgGGG..',
  '.GGGGGggGGGGGG..',
  '.GGgGGGGGGgGGG..',
  '.GGGGGggGGGGGG..',
  '.YYYYYYYYYYYYY..',
  '..YYYYYYYYYYY...',
  '...SSS....SSS...',
  '...SSS....SSS...',
];
const List<String> _shellRows = <String>[
  '....GGGGGGGG....',
  '..GGGGggGGGGGG..',
  '.GGgGGggGGgGGGG.',
  '.GGGGGggGGGGGGG.',
  '.GGgGGGGGGgGGGG.',
  '.GGGGGggGGGGGGG.',
  '.YYYYYYYYYYYYYY.',
  '..YYYYYYYYYYYY..',
];

const List<String> _spinyA = <String>[
  '....W...W...W...',
  '...WW..WWW..WW..',
  '..RRRRRRRRRRRR..',
  '.RRrRRRRRRRRrRR.',
  '.RRRRRRrrRRRRRR.',
  '.RRRRRRRRRRRRRR.',
  '.YYYYYYYYYYYYYY.',
  '..SSWKSSSSWKSS..',
  '..SSSSSSSSSSSS..',
  '..nn..nnnn..nn..',
];
const List<String> _spinyB = <String>[
  '....W...W...W...',
  '...WW..WWW..WW..',
  '..RRRRRRRRRRRR..',
  '.RRrRRRRRRRRrRR.',
  '.RRRRRRrrRRRRRR.',
  '.RRRRRRRRRRRRRR.',
  '.YYYYYYYYYYYYYY.',
  '..SSWKSSSSWKSS..',
  '..SSSSSSSSSSSS..',
  '...nn.nnnn.nn...',
];

const List<String> _bossRows = <String>[
  '........W..W....',
  '........WW.WW...',
  '.W..W..OOOOOO...',
  '.WW.WW.OOKOKOO..',
  '.WWWWWOOOOOOOOO.',
  'GGGGGGOOWWWWWOO.',
  'GGgGGGGOOOOOOO..',
  'GGGGggGGGOOOO...',
  'GGgGGGGGGOO.....',
  'GGGGGGGGGGGO....',
  '.YYYYYYYYYYY....',
  '.YYYYYYYYYYY....',
  '..OOO....OOO....',
  '..OOOO...OOOO...',
  '..oooo...oooo...',
];

const List<String> _heartRows = <String>[
  '.RRR.RRR.',
  'RPPRRRRRR',
  'RPRRRRRRR',
  'RRRRRRRRR',
  '.RRRRRRR.',
  '..RRRRR..',
  '...RRR...',
  '....R....',
];

const List<String> _qGlyph = <String>[
  '.WWWW.',
  'WW..WW',
  '....WW',
  '...WW.',
  '..WW..',
  '..WW..',
  '......',
  '..WW..',
];

/// Holds every pre-rendered pixel sprite used by the game.
class Sprites {
  static final Sprites I = Sprites._();

  late final List<PixelSprite> alexRun;
  late final PixelSprite alexIdle;
  late final PixelSprite alexJump;
  late final PixelSprite alexCheer;
  late final PixelSprite princessA;
  late final PixelSprite princessB;
  late final PixelSprite critterA;
  late final PixelSprite critterB;
  late final PixelSprite critterFlat;
  late final PixelSprite turtleA;
  late final PixelSprite turtleB;
  late final PixelSprite shell;
  late final PixelSprite spinyA;
  late final PixelSprite spinyB;
  late final PixelSprite boss;
  late final PixelSprite heart;
  late final PixelSprite qGlyph;
  late final PixelSprite qGlyphShadow;

  Sprites._() {
    alexIdle = PixelSprite.build(_alexFrame(_alexTorsoIdle, _alexLegsIdle), _alexPal);
    alexJump = PixelSprite.build(_alexFrame(_alexTorsoJump, _alexLegsJump), _alexPal);
    alexCheer = PixelSprite.build(_alexFrame(_alexTorsoCheer, _alexLegsJump), _alexPal);
    alexRun = <PixelSprite>[
      PixelSprite.build(_alexFrame(_alexTorsoRunA, _alexLegsRunA), _alexPal),
      PixelSprite.build(_alexFrame(_alexTorsoRunB, _alexLegsRunB), _alexPal),
      PixelSprite.build(_alexFrame(_alexTorsoRunA, _alexLegsRunC), _alexPal),
      PixelSprite.build(_alexFrame(_alexTorsoRunB, _alexLegsRunB), _alexPal),
    ];
    princessA = PixelSprite.build(_princessA, _princessPal);
    princessB = PixelSprite.build(_princessWave(_princessA), _princessPal);
    critterA = PixelSprite.build(_critterA, _enemyPal);
    critterB = PixelSprite.build(_critterB, _enemyPal);
    critterFlat = PixelSprite.build(_critterFlat, _enemyPal, minHeight: 16);
    turtleA = PixelSprite.build(_turtleA, _enemyPal, minHeight: 16);
    turtleB = PixelSprite.build(_turtleB, _enemyPal, minHeight: 16);
    shell = PixelSprite.build(_shellRows, _enemyPal, minHeight: 16);
    spinyA = PixelSprite.build(_spinyA, _enemyPal, minHeight: 16);
    spinyB = PixelSprite.build(_spinyB, _enemyPal, minHeight: 16);
    boss = PixelSprite.build(_bossRows, _enemyPal, minHeight: 16);
    heart = PixelSprite.build(_heartRows, _heartPal);
    qGlyph = PixelSprite.build(_qGlyph, const <String, Color>{'W': Color(0xFFFFF6D0)});
    qGlyphShadow = PixelSprite.build(_qGlyph, const <String, Color>{'W': Color(0xFF9A4F0C)});
  }
}

// ---------------------------------------------------------------------------
// 3. ARCADE AUDIO  -  8-bit WAV synthesizer + player
// ---------------------------------------------------------------------------

enum Wave { square, pulse, triangle, saw, noise }

/// One synthesized note: frequency (Hz, 0 = rest), duration (s), volume.
class Tone {
  final double freq;
  final double dur;
  final double vol;
  final Wave wave;
  final double slideTo;
  const Tone(this.freq, this.dur, {this.vol = 0.5, this.wave = Wave.square, this.slideTo = 0});
}

class Synth {
  static const int rate = 22050;

  static double noteHz(String name) {
    const Map<String, int> semis = <String, int>{
      'C': 0, 'D': 2, 'E': 4, 'F': 5, 'G': 7, 'A': 9, 'B': 11,
    };
    int s = semis[name[0]] ?? 0;
    int i = 1;
    if (i < name.length && name[i] == '#') {
      s += 1;
      i++;
    } else if (i < name.length && name[i] == 'b') {
      s -= 1;
      i++;
    }
    final int oct = int.parse(name.substring(i));
    final int midi = 12 * (oct + 1) + s;
    return 440.0 * math.pow(2.0, (midi - 69) / 12.0).toDouble();
  }

  /// Builds a monophonic line from text like "C5 E5*2 R G5".
  /// `*n` multiplies the note length, `R` is a rest.
  static List<Tone> seq(String notes, double beat,
      {double vol = 0.4, Wave wave = Wave.square, double gap = 0.0}) {
    final List<Tone> out = <Tone>[];
    for (final String tok in notes.split(RegExp(r'\s+'))) {
      if (tok.isEmpty) continue;
      double mult = 1.0;
      String name = tok;
      final int star = tok.indexOf('*');
      if (star > 0) {
        mult = double.parse(tok.substring(star + 1));
        name = tok.substring(0, star);
      }
      final double d = beat * mult;
      if (name == 'R') {
        out.add(Tone(0, d));
      } else {
        final double f = noteHz(name);
        if (gap > 0) {
          out.add(Tone(f, d - gap, vol: vol, wave: wave));
          out.add(Tone(0, gap));
        } else {
          out.add(Tone(f, d, vol: vol, wave: wave));
        }
      }
    }
    return out;
  }

  static Uint8List render(List<List<Tone>> voices) {
    double total = 0;
    for (final List<Tone> v in voices) {
      double t = 0;
      for (final Tone n in v) {
        t += n.dur;
      }
      total = math.max(total, t);
    }
    final int n = (total * rate).ceil() + (0.06 * rate).ceil();
    final Float64List mix = Float64List(n);
    int rnd = 12345;
    for (final List<Tone> voice in voices) {
      int pos = 0;
      for (final Tone tone in voice) {
        final int len = (tone.dur * rate).round();
        if (tone.freq > 0) {
          double phase = 0;
          double held = 0;
          final int relLen = math.max(1, (0.012 * rate).round());
          for (int i = 0; i < len && pos + i < n; i++) {
            final double t = i / len;
            final double f = tone.slideTo > 0 ? tone.freq + (tone.slideTo - tone.freq) * t : tone.freq;
            phase += f / rate;
            bool wrapped = false;
            if (phase >= 1.0) {
              phase -= 1.0;
              wrapped = true;
            }
            double s;
            switch (tone.wave) {
              case Wave.square:
                s = phase < 0.5 ? 1.0 : -1.0;
                break;
              case Wave.pulse:
                s = phase < 0.25 ? 1.0 : -1.0;
                break;
              case Wave.triangle:
                s = phase < 0.5 ? phase * 4 - 1 : 3 - phase * 4;
                break;
              case Wave.saw:
                s = 2 * phase - 1;
                break;
              case Wave.noise:
                if (wrapped || i == 0) {
                  rnd = (rnd * 1103515245 + 12345) & 0x7fffffff;
                  held = ((rnd >> 8) & 0xff) / 127.5 - 1.0;
                }
                s = held;
                break;
            }
            final double attack = math.min(1.0, i / 90.0);
            final double release = math.min(1.0, (len - i) / relLen);
            final double decay = 1.0 - 0.45 * t;
            mix[pos + i] += s * tone.vol * attack * release * decay;
          }
        }
        pos += len;
      }
    }
    final ByteData bd = ByteData(44 + n * 2);
    void str(int off, String s) {
      for (int i = 0; i < s.length; i++) {
        bd.setUint8(off + i, s.codeUnitAt(i));
      }
    }

    str(0, 'RIFF');
    bd.setUint32(4, 36 + n * 2, Endian.little);
    str(8, 'WAVE');
    str(12, 'fmt ');
    bd.setUint32(16, 16, Endian.little);
    bd.setUint16(20, 1, Endian.little);
    bd.setUint16(22, 1, Endian.little);
    bd.setUint32(24, rate, Endian.little);
    bd.setUint32(28, rate * 2, Endian.little);
    bd.setUint16(32, 2, Endian.little);
    bd.setUint16(34, 16, Endian.little);
    str(36, 'data');
    bd.setUint32(40, n * 2, Endian.little);
    for (int i = 0; i < n; i++) {
      double v = mix[i];
      if (v > 1.0) v = 1.0;
      if (v < -1.0) v = -1.0;
      bd.setInt16(44 + i * 2, (v * 0.85 * 32767).round(), Endian.little);
    }
    return bd.buffer.asUint8List();
  }
}

String _arp(String a, String b, String c) => '$a $b $c $b $a $b $c $b';

/// Plays synthesized sound effects and chiptune music.
class ArcadeAudio {
  final Map<String, Uint8List> _cache = <String, Uint8List>{};
  final List<AudioPlayer> _pool = <AudioPlayer>[];
  AudioPlayer? _music;
  int _next = 0;
  bool ready = false;
  bool muted = false;
  String? _currentMusic;

  late final Map<String, Uint8List Function()> _recipes = <String, Uint8List Function()>{
    'jump': () => Synth.render(<List<Tone>>[
          <Tone>[const Tone(260, 0.17, vol: 0.32, slideTo: 760)],
        ]),
    'coin': () => Synth.render(<List<Tone>>[
          <Tone>[
            const Tone(988, 0.07, vol: 0.3, wave: Wave.pulse),
            const Tone(1319, 0.30, vol: 0.3, wave: Wave.pulse),
          ],
        ]),
    'bump': () => Synth.render(<List<Tone>>[
          <Tone>[const Tone(150, 0.10, vol: 0.6, wave: Wave.triangle, slideTo: 70)],
          <Tone>[const Tone(300, 0.04, vol: 0.2, wave: Wave.noise)],
        ]),
    'stomp': () => Synth.render(<List<Tone>>[
          <Tone>[const Tone(520, 0.09, vol: 0.35, slideTo: 130)],
          <Tone>[const Tone(900, 0.05, vol: 0.15, wave: Wave.noise)],
        ]),
    'kick': () => Synth.render(<List<Tone>>[
          <Tone>[const Tone(180, 0.12, vol: 0.35, wave: Wave.pulse, slideTo: 520)],
        ]),
    'item': () => Synth.render(<List<Tone>>[
          <Tone>[const Tone(300, 0.22, vol: 0.3, wave: Wave.triangle, slideTo: 900)],
        ]),
    'powerup': () => Synth.render(<List<Tone>>[
          Synth.seq('C5 E5 G5 C6 E6 G6 C7', 0.055, vol: 0.28, wave: Wave.pulse),
        ]),
    'oneup': () => Synth.render(<List<Tone>>[
          Synth.seq('E5 G5 E6 C6 D6 G6', 0.085, vol: 0.28),
        ]),
    'hurt': () => Synth.render(<List<Tone>>[
          <Tone>[const Tone(420, 0.28, vol: 0.35, wave: Wave.saw, slideTo: 90)],
        ]),
    'die': () => Synth.render(<List<Tone>>[
          Synth.seq('B4 F5 R F5*1.5 E5 D5 C5*2 E4 C4*3', 0.09, vol: 0.3, wave: Wave.pulse),
          Synth.seq('G3*3 R*2 C3*2 R G2*4', 0.09, vol: 0.4, wave: Wave.triangle),
        ]),
    'fire': () => Synth.render(<List<Tone>>[
          <Tone>[const Tone(800, 0.2, vol: 0.25, wave: Wave.noise, slideTo: 200)],
        ]),
    'bosshit': () => Synth.render(<List<Tone>>[
          <Tone>[const Tone(220, 0.35, vol: 0.4, wave: Wave.saw, slideTo: 60)],
          <Tone>[const Tone(500, 0.3, vol: 0.3, wave: Wave.noise, slideTo: 100)],
        ]),
    'boom': () => Synth.render(<List<Tone>>[
          <Tone>[const Tone(600, 0.9, vol: 0.45, wave: Wave.noise, slideTo: 40)],
          <Tone>[const Tone(200, 0.9, vol: 0.4, wave: Wave.triangle, slideTo: 40)],
        ]),
    'firework': () => Synth.render(<List<Tone>>[
          <Tone>[const Tone(700, 0.35, vol: 0.30, wave: Wave.noise, slideTo: 120)],
          <Tone>[const Tone(1500, 0.18, vol: 0.12, wave: Wave.pulse, slideTo: 300)],
        ]),
    'start': () => Synth.render(<List<Tone>>[
          Synth.seq('C5 E5 G5 C6*3', 0.09, vol: 0.3, wave: Wave.pulse),
          Synth.seq('C3 G3 C4*3', 0.09, vol: 0.4, wave: Wave.triangle),
        ]),
    'checkpoint': () => Synth.render(<List<Tone>>[
          Synth.seq('G5 C6 E6 G6*2', 0.07, vol: 0.28, wave: Wave.pulse),
        ]),
    'clear': () => Synth.render(<List<Tone>>[
          Synth.seq('G4 C5 E5 G5 C6*2 R E5 G5 C6 E6*3', 0.11, vol: 0.3, wave: Wave.pulse),
          Synth.seq('C4 E4 G4 C5*2 R C4 E4 G4 C5*4', 0.11, vol: 0.2),
          Synth.seq('C3*3 G3*3 C3*2 G3*2 C3*5', 0.11, vol: 0.45, wave: Wave.triangle),
        ]),
    'gameover': () => Synth.render(<List<Tone>>[
          Synth.seq('C5*2 G4*2 E4*2 A4 B4 A4 Ab4 Bb4 Ab4 G4*4', 0.14, vol: 0.3, wave: Wave.pulse),
          Synth.seq('E3*4 C3*4 F3*2 C3*2 G2*4', 0.14, vol: 0.4, wave: Wave.triangle),
        ]),
    'music1': () => Synth.render(<List<Tone>>[
          Synth.seq(
              'E5 G5 C6 G5 E5 G5 C6*2 D5 F5 A5 F5 D5 F5 A5*2 C5 E5 G5 E5 D5 F5 E5 D5 C5*2 E5*2 G5*4 '
              'A5 G5 E5 G5 A5 G5 E5*2 G5 F5 D5 F5 G5 F5 D5*2 E5 D5 C5 D5 E5 G5 A5 G5 C6*4 G5*4',
              0.15,
              vol: 0.2,
              wave: Wave.pulse),
          Synth.seq(
              'C3*2 G3*2 C3*2 G3*2 D3*2 A3*2 D3*2 A3*2 F3*2 C3*2 G3*2 G2*2 C3*2 G3*2 C3*4 '
              'A2*2 E3*2 A2*2 E3*2 G2*2 D3*2 G2*2 D3*2 C3*2 G3*2 C3*2 E3*2 F3*2 G3*2 C3*4',
              0.15,
              vol: 0.4,
              wave: Wave.triangle),
        ]),
    'music2': () => Synth.render(<List<Tone>>[
          Synth.seq(
              'A4 C5 E5 A5 E5 C5 E5 R G4 B4 D5 G5 D5 B4 D5 R F4 A4 C5 F5 E5 C5 A4 C5 E5*2 D5*2 E5*2 R*2 '
              'A5*2 G5 E5 D5*2 E5*2 G5*2 F5 E5 D5*2 C5*2 F5*2 E5 D5 C5 B4 C5*2 A4*2 E5*2 A4*2 A4*4',
              0.14,
              vol: 0.2,
              wave: Wave.square),
          Synth.seq(
              'A2*2 A3*2 A2*2 A3*2 G2*2 G3*2 G2*2 G3*2 F2*2 F3*2 F2*2 F3*2 E2*2 E3*2 E2*2 B2*2 '
              'A2*2 A3*2 A2*2 A3*2 G2*2 G3*2 G2*2 G3*2 F2*2 F3*2 F2*2 F3*2 E2*2 E3*2 E2*2 E3*2',
              0.14,
              vol: 0.42,
              wave: Wave.triangle),
        ]),
    'music3': () => Synth.render(<List<Tone>>[
          Synth.seq(
              'D5 R F5 R A5 R F5 R C#5 R E5 R G5 R E5 R Bb4 D5 F5 D5 Bb4 D5 F5 R A4*2 C#5*2 E5*4 '
              'D5 F5 A5 D6 C6 A5 F5 A5 Bb5 A5 G5 F5 E5*2 C#5*2 D5 F5 A5 F5 D5 F5 A5 R A5*2 G5*2 D5*4',
              0.15,
              vol: 0.19,
              wave: Wave.pulse),
          Synth.seq(
              'D2*4 D3*4 A2*4 A3*4 Bb2*4 Bb3*4 A2*4 A3*4 '
              'D2*4 D3*4 F2*4 F3*4 G2*4 G3*4 A2*4 A3*4',
              0.15,
              vol: 0.42,
              wave: Wave.triangle),
        ]),
    'love': () => Synth.render(<List<Tone>>[
          Synth.seq(
              'G5*2 E5 G5 C6*4 B5*2 G5 B5 D6*4 A5*2 E5 A5 C6*2 B5*2 G5*2 E5 G5 B5*4 '
              'A5*2 F5 A5 C6*4 G5*2 E5 G5 C6*2 E6*2 F6*2 E6 D6 C6*2 A5*2 G5*2 B5*2 D6*4 '
              'E6*2 C6 E6 G6*4 D6*2 B5 D6 G6*4 C6*2 A5 C6 E6*2 D6*2 B5*2 G5 B5 D6*4 '
              'C6*2 A5 C6 F6*4 E6*2 C6 E6 G6*2 E6*2 D6*2 B5 D6 G5*2 C6*6',
              0.22,
              vol: 0.2,
              wave: Wave.pulse),
          Synth.seq(
              '${_arp('C3', 'G3', 'C4')} ${_arp('G2', 'D3', 'G3')} ${_arp('A2', 'E3', 'A3')} ${_arp('E2', 'B2', 'E3')} '
              '${_arp('F2', 'C3', 'F3')} ${_arp('C3', 'G3', 'C4')} ${_arp('F2', 'C3', 'F3')} ${_arp('G2', 'D3', 'G3')} '
              '${_arp('C3', 'G3', 'C4')} ${_arp('G2', 'D3', 'G3')} ${_arp('A2', 'E3', 'A3')} ${_arp('E2', 'B2', 'E3')} '
              '${_arp('F2', 'C3', 'F3')} ${_arp('C3', 'G3', 'C4')} ${_arp('G2', 'D3', 'G3')} C3*8',
              0.22,
              vol: 0.36,
              wave: Wave.triangle),
        ]),
  };

  Future<void> init() async {
    try {
      await AudioPlayer.global.setAudioContext(
        AudioContextConfig(focus: AudioContextConfigFocus.mixWithOthers).build(),
      );
    } catch (_) {}
    try {
      for (int i = 0; i < 6; i++) {
        final AudioPlayer p = AudioPlayer();
        await p.setReleaseMode(ReleaseMode.stop);
        _pool.add(p);
      }
      _music = AudioPlayer();
      ready = true;
    } catch (_) {
      ready = false;
    }
  }

  Uint8List? _get(String key) {
    final Uint8List? hit = _cache[key];
    if (hit != null) return hit;
    final Uint8List Function()? recipe = _recipes[key];
    if (recipe == null) return null;
    final Uint8List bytes = recipe();
    _cache[key] = bytes;
    return bytes;
  }

  void _safe(Future<void> Function() f) {
    try {
      f().catchError((Object e) {});
    } catch (_) {}
  }

  /// Pre-render the effects that are needed instantly during gameplay.
  void warmUp() {
    for (final String k in <String>['jump', 'coin', 'bump', 'stomp', 'hurt', 'item', 'powerup']) {
      _get(k);
    }
  }

  void play(String name, {double volume = 0.8}) {
    if (muted || !ready || _pool.isEmpty) return;
    final Uint8List? bytes = _get(name);
    if (bytes == null) return;
    final AudioPlayer p = _pool[_next];
    _next = (_next + 1) % _pool.length;
    _safe(() => p.play(BytesSource(bytes, mimeType: 'audio/wav'), volume: volume));
  }

  void playMusic(String name, {bool loop = true, double volume = 0.45}) {
    _currentMusic = name;
    if (muted || !ready || _music == null) return;
    final Uint8List? bytes = _get(name);
    if (bytes == null) return;
    final AudioPlayer m = _music!;
    _safe(() async {
      await m.stop();
      await m.setReleaseMode(loop ? ReleaseMode.loop : ReleaseMode.stop);
      await m.play(BytesSource(bytes, mimeType: 'audio/wav'), volume: volume);
    });
  }

  void stopMusic() {
    _currentMusic = null;
    final AudioPlayer? m = _music;
    if (m == null) return;
    _safe(() => m.stop());
  }

  void pauseMusic() {
    final AudioPlayer? m = _music;
    if (m == null) return;
    _safe(() => m.pause());
  }

  void resumeMusic() {
    final AudioPlayer? m = _music;
    if (m == null || muted) return;
    _safe(() => m.resume());
  }

  void toggleMute() {
    muted = !muted;
    if (muted) {
      final AudioPlayer? m = _music;
      if (m != null) {
        _safe(() => m.stop());
      }
    } else if (_currentMusic != null) {
      playMusic(_currentMusic!);
    }
  }
}

// ---------------------------------------------------------------------------
// 4. LEVEL DATA + BUILDER
// ---------------------------------------------------------------------------

/// Tile ids used in the level grids.
class Tl {
  static const int empty = 0;
  static const int ground = 1;
  static const int dirt = 2;
  static const int brick = 3;
  static const int qblock = 4;
  static const int used = 5;
  static const int pipeTL = 6;
  static const int pipeTR = 7;
  static const int pipeBL = 8;
  static const int pipeBR = 9;
  static const int lava = 10;
  static const int spike = 11;
  static const int stone = 12;
  static const int bridge = 13;
  static const int hard = 14;
  static const int lavaDeep = 15;
  static const int gate = 16;

  static bool solid(int t) => (t >= 1 && t <= 9) || t == 12 || t == 13 || t == 14 || t == 16;
  static bool isLava(int t) => t == lava || t == lavaDeep;
}

enum Content { coin, multi, heart }

class BlockContent {
  Content kind;
  int count;
  BlockContent(this.kind, this.count);
}

enum EType { critter, turtle, shell, spiny, jumper, boss }

class EnemySpawn {
  final EType type;
  final double x; // left (px)
  final double y; // surface y (px) the enemy stands on
  const EnemySpawn(this.type, this.x, this.y);
}

class PlatSpawn {
  final double x, y; // tile coords of the platform's centre position
  final int tiles;
  final double rx, ry, speed, phase; // movement amplitude (tiles) + speed
  const PlatSpawn(this.x, this.y, this.tiles, this.rx, this.ry, this.speed, this.phase);
}

class BarSpawn {
  final double px, py;
  final int balls;
  final double speed;
  final double angle;
  const BarSpawn(this.px, this.py, this.balls, this.speed, this.angle);
}

String worldLabel(int idx) {
  if (idx < 4) return '1-${idx + 1}';
  if (idx < 7) return '2-${idx - 3}';
  return '3-${idx - 6}';
}

class Level {
  final int index;
  final String name;
  final int theme; // 0 meadow, 1 canyon, 2 castle
  final int cols;
  final List<List<int>> tiles;
  final Map<int, BlockContent> contents = <int, BlockContent>{};
  final List<EnemySpawn> enemies = <EnemySpawn>[];
  final List<Offset> coins = <Offset>[];
  final List<PlatSpawn> platforms = <PlatSpawn>[];
  final List<BarSpawn> bars = <BarSpawn>[];
  final List<Offset> gateCells = <Offset>[];
  double startX = 3 * kTile;
  double flagX = -1;
  double cpX = -1;
  double princessX = -1;
  double bossX0 = 0;
  double bossX1 = 0;

  Level(this.index, this.name, this.theme, this.cols)
      : tiles = List<List<int>>.generate(kRows, (_) => List<int>.filled(cols, 0));

  double get widthPx => cols * kTile;

  int tileAt(int c, int r) {
    if (c < 0 || c >= cols) return Tl.stone; // invisible walls on the sides
    if (r < 0) return Tl.empty;
    if (r >= kRows) return Tl.empty;
    return tiles[r][c];
  }

  // ---- builder helpers ----
  void set(int x, int y, int t) {
    if (x >= 0 && x < cols && y >= 0 && y < kRows) tiles[y][x] = t;
  }

  void ground(int x0, int x1, {int top = kGroundRow}) {
    for (int x = x0; x < x1; x++) {
      set(x, top, Tl.ground);
      for (int y = top + 1; y < kRows; y++) {
        set(x, y, Tl.dirt);
      }
    }
  }

  void gap(int x0, int x1) {
    for (int x = x0; x < x1; x++) {
      for (int y = kGroundRow; y < kRows; y++) {
        set(x, y, Tl.empty);
      }
    }
  }

  void lavaPit(int x0, int x1) {
    for (int x = x0; x < x1; x++) {
      set(x, kGroundRow, Tl.lava);
      set(x, kRows - 1, Tl.lavaDeep);
    }
  }

  void bridge(int x0, int x1) {
    for (int x = x0; x < x1; x++) {
      set(x, kGroundRow, Tl.bridge);
      set(x, kRows - 1, Tl.lava);
    }
  }

  void bricks(int x, int y, int n) {
    for (int i = 0; i < n; i++) {
      set(x + i, y, Tl.brick);
    }
  }

  void blocks(int x, int y, int n, {int type = Tl.hard}) {
    for (int i = 0; i < n; i++) {
      set(x + i, y, type);
    }
  }

  void qs(int x, int y, Content c) {
    set(x, y, Tl.qblock);
    contents[y * 10000 + x] = BlockContent(c, 1);
  }

  void multiBrick(int x, int y, int n) {
    set(x, y, Tl.brick);
    contents[y * 10000 + x] = BlockContent(Content.multi, n);
  }

  void pipe(int x, int h) {
    final int top = kGroundRow - h;
    set(x, top, Tl.pipeTL);
    set(x + 1, top, Tl.pipeTR);
    for (int y = top + 1; y < kGroundRow; y++) {
      set(x, y, Tl.pipeBL);
      set(x + 1, y, Tl.pipeBR);
    }
  }

  void stairs(int x, int n, {bool up = true}) {
    for (int i = 0; i < n; i++) {
      final int height = i + 1;
      final int col = up ? x + i : x + (n - 1 - i);
      for (int h = 1; h <= height; h++) {
        set(col, kGroundRow - h, Tl.hard);
      }
    }
  }

  void spikes(int x, int n, {int row = kGroundRow - 1}) {
    for (int i = 0; i < n; i++) {
      set(x + i, row, Tl.spike);
    }
  }

  void ceiling(int x0, int x1, int rows) {
    for (int x = x0; x < x1; x++) {
      for (int y = 0; y < rows; y++) {
        set(x, y, Tl.stone);
      }
    }
  }

  void coinRow(int x, int y, int n) {
    for (int i = 0; i < n; i++) {
      coins.add(Offset((x + i) * kTile + 8, y * kTile + 8));
    }
  }

  void coinArc(int x, int y, int n) {
    for (int i = 0; i < n; i++) {
      final double lift = math.sin(math.pi * (i + 0.5) / n) * 26;
      coins.add(Offset((x + i) * kTile + 8, y * kTile + 8 - lift));
    }
  }

  void enemy(EType t, double x, {int row = kGroundRow}) {
    enemies.add(EnemySpawn(t, x * kTile, row * kTile));
  }

  void jumper(int x, {int row = kGroundRow + 1}) {
    enemies.add(EnemySpawn(EType.jumper, x * kTile, row * kTile));
  }

  void platform(double x, double y, {int tiles = 3, double rx = 0, double ry = 0, double speed = 1.6, double phase = 0}) {
    platforms.add(PlatSpawn(x, y, tiles, rx, ry, speed, phase));
  }

  void firebar(int x, int y, int balls, {double speed = 1.5, double angle = 0}) {
    set(x, y, Tl.stone);
    bars.add(BarSpawn(x * kTile + 8, y * kTile + 8, balls, speed, angle));
  }

  void checkpoint(int x) {
    cpX = x * kTile;
  }

  void finish(int x) {
    flagX = x * kTile;
  }

  void bossArena(int b0, int b1) {
    bridge(b0, b1);
    bossX0 = (b0 + 1) * kTile;
    bossX1 = (b1 - 1) * kTile;
    enemies.add(EnemySpawn(EType.boss, (b1 - 5) * kTile, kGroundRow * kTile));
    final int gc = b1;
    for (int y = 5; y < kGroundRow; y++) {
      set(gc, y, Tl.gate);
      gateCells.add(Offset(gc.toDouble(), y.toDouble()));
    }
  }
}

// ---- The ten levels --------------------------------------------------------

Level buildLevel(int i) {
  switch (i) {
    case 0:
      return _level1();
    case 1:
      return _level2();
    case 2:
      return _level3();
    case 3:
      return _level4();
    case 4:
      return _level5();
    case 5:
      return _level6();
    case 6:
      return _level7();
    case 7:
      return _level8();
    case 8:
      return _level9();
    default:
      return _level10();
  }
}

/// 1-1  A gentle walk through the meadow.
Level _level1() {
  final Level L = Level(0, 'Meadow Stroll', 0, 140);
  L.ground(0, 140);
  L.coinRow(8, 11, 3);
  L.qs(13, 9, Content.coin);
  L.bricks(16, 9, 1);
  L.qs(17, 9, Content.heart);
  L.bricks(18, 9, 1);
  L.qs(19, 9, Content.coin);
  L.bricks(20, 9, 1);
  L.qs(18, 5, Content.coin);
  L.enemy(EType.critter, 25);
  L.pipe(29, 2);
  L.coinRow(33, 10, 3);
  L.enemy(EType.critter, 35);
  L.pipe(39, 3);
  L.enemy(EType.critter, 44);
  L.enemy(EType.critter, 46);
  L.gap(51, 54);
  L.coinArc(51, 10, 3);
  L.pipe(57, 2);
  L.bricks(61, 9, 2);
  L.qs(63, 9, Content.coin);
  L.bricks(64, 9, 2);
  L.coinRow(61, 7, 5);
  L.checkpoint(68);
  L.enemy(EType.turtle, 74);
  L.coinRow(77, 10, 4);
  L.stairs(82, 4);
  L.gap(86, 89);
  L.stairs(89, 4, up: false);
  L.coinArc(86, 7, 3);
  L.enemy(EType.critter, 97);
  L.enemy(EType.critter, 99);
  L.enemy(EType.critter, 101);
  L.qs(99, 9, Content.heart);
  L.multiBrick(104, 9, 6);
  L.bricks(103, 9, 1);
  L.bricks(105, 9, 1);
  L.pipe(109, 3);
  L.enemy(EType.turtle, 114);
  L.bricks(117, 9, 3);
  L.qs(118, 5, Content.coin);
  L.enemy(EType.critter, 122);
  L.finish(129);
  return L;
}

/// 1-2  Brick hills and the first spikes.
Level _level2() {
  final Level L = Level(1, 'Brick Hills', 0, 165);
  L.ground(0, 165);
  L.enemy(EType.critter, 18);
  L.bricks(10, 9, 1);
  L.qs(11, 9, Content.coin);
  L.bricks(12, 9, 1);
  L.ground(22, 30, top: 12);
  L.enemy(EType.critter, 26, row: 12);
  L.coinRow(23, 9, 6);
  L.ground(36, 48, top: 11);
  L.enemy(EType.turtle, 41, row: 11);
  L.bricks(38, 7, 1);
  L.qs(39, 7, Content.heart);
  L.bricks(40, 7, 3);
  L.coinRow(43, 8, 3);
  L.spikes(53, 3);
  L.coinArc(52, 10, 5);
  L.enemy(EType.critter, 61);
  L.enemy(EType.critter, 63);
  L.gap(65, 82);
  L.bricks(66, 10, 3);
  L.bricks(71, 9, 1);
  L.qs(72, 9, Content.coin);
  L.bricks(73, 9, 1);
  L.bricks(77, 10, 3);
  L.coinRow(66, 8, 3);
  L.coinRow(71, 7, 3);
  L.coinRow(77, 8, 3);
  L.coinArc(69, 9, 2);
  L.coinArc(74, 8, 3);
  L.checkpoint(86);
  L.enemy(EType.turtle, 90);
  L.enemy(EType.turtle, 95);
  L.pipe(98, 2);
  L.enemy(EType.critter, 101);
  L.pipe(104, 3);
  L.multiBrick(108, 9, 8);
  L.bricks(107, 9, 1);
  L.bricks(109, 9, 1);
  L.qs(108, 5, Content.heart);
  L.spikes(112, 2);
  L.spikes(117, 2);
  L.coinArc(111, 9, 4);
  L.coinArc(116, 9, 4);
  L.ground(122, 132, top: 12);
  L.enemy(EType.critter, 125, row: 12);
  L.enemy(EType.critter, 128, row: 12);
  L.stairs(135, 5);
  L.gap(140, 143);
  L.stairs(143, 5, up: false);
  L.coinArc(140, 6, 3);
  L.enemy(EType.turtle, 151);
  L.enemy(EType.critter, 154);
  L.finish(158);
  return L;
}

/// 1-3  Pipe garden.
Level _level3() {
  final Level L = Level(2, 'Pipe Garden', 0, 175);
  L.ground(0, 175);
  L.pipe(12, 1);
  L.pipe(16, 2);
  L.pipe(20, 3);
  L.pipe(24, 2);
  L.enemy(EType.critter, 14);
  L.coinRow(12, 10, 2);
  L.coinRow(20, 8, 2);
  L.qs(30, 9, Content.coin);
  L.qs(32, 9, Content.heart);
  L.qs(34, 9, Content.coin);
  L.enemy(EType.turtle, 37);
  L.gap(41, 44);
  L.coinArc(41, 10, 3);
  L.pipe(49, 3);
  L.enemy(EType.turtle, 52);
  L.pipe(56, 2);
  L.gap(60, 63);
  L.gap(66, 69);
  L.coinArc(60, 10, 3);
  L.coinArc(66, 10, 3);
  L.bricks(72, 9, 3);
  L.coinRow(72, 7, 3);
  L.checkpoint(76);
  L.enemy(EType.critter, 80);
  L.enemy(EType.critter, 82);
  L.enemy(EType.critter, 84);
  L.enemy(EType.critter, 86);
  L.qs(83, 9, Content.heart);
  L.pipe(90, 3);
  L.pipe(95, 3);
  L.coinRow(92, 9, 2);
  L.enemy(EType.critter, 93);
  L.pipe(100, 2);
  L.spikes(104, 3);
  L.coinArc(103, 9, 5);
  L.enemy(EType.turtle, 110);
  L.enemy(EType.turtle, 113);
  L.multiBrick(117, 9, 10);
  L.bricks(116, 9, 1);
  L.bricks(118, 9, 1);
  L.pipe(123, 3);
  L.gap(127, 131);
  L.bricks(128, 10, 2);
  L.coinArc(127, 8, 4);
  L.pipe(135, 1);
  L.pipe(138, 2);
  L.pipe(141, 3);
  L.enemy(EType.critter, 147);
  L.enemy(EType.critter, 150);
  L.stairs(154, 5);
  L.finish(163);
  return L;
}

/// 1-4  Sky garden over long pits.
Level _level4() {
  final Level L = Level(3, 'Sky Garden', 0, 185);
  L.ground(0, 185);
  L.enemy(EType.critter, 16);
  L.qs(12, 9, Content.heart);
  L.gap(28, 62);
  L.bricks(30, 10, 3);
  L.bricks(36, 9, 3);
  L.qs(37, 9, Content.coin);
  L.bricks(42, 10, 2);
  L.bricks(47, 9, 2);
  L.bricks(52, 10, 3);
  L.bricks(57, 9, 3);
  L.coinRow(30, 8, 3);
  L.coinRow(36, 7, 3);
  L.coinRow(42, 8, 2);
  L.coinRow(47, 7, 2);
  L.coinRow(52, 8, 3);
  L.coinRow(57, 7, 3);
  L.coinArc(33, 9, 3);
  L.coinArc(39, 8, 3);
  L.coinArc(44, 8, 3);
  L.coinArc(49, 8, 3);
  L.coinArc(55, 8, 2);
  L.enemy(EType.spiny, 70);
  L.enemy(EType.critter, 74);
  L.enemy(EType.spiny, 78);
  L.checkpoint(82);
  L.qs(86, 9, Content.heart);
  L.bricks(85, 9, 1);
  L.bricks(87, 9, 1);
  L.pipe(92, 3);
  L.enemy(EType.turtle, 96);
  L.spikes(100, 4);
  L.coinArc(99, 9, 6);
  L.enemy(EType.critter, 107);
  L.enemy(EType.critter, 109);
  L.gap(113, 150);
  L.bricks(115, 10, 3);
  L.bricks(120, 9, 2);
  L.bricks(125, 10, 2);
  L.qs(126, 6, Content.coin);
  L.bricks(130, 9, 3);
  L.bricks(135, 10, 2);
  L.bricks(140, 9, 2);
  L.bricks(145, 10, 3);
  L.coinRow(115, 8, 3);
  L.coinRow(120, 7, 2);
  L.coinRow(130, 7, 3);
  L.coinRow(145, 8, 3);
  L.coinArc(118, 9, 2);
  L.coinArc(122, 8, 3);
  L.coinArc(127, 8, 3);
  L.coinArc(133, 8, 2);
  L.coinArc(137, 8, 3);
  L.coinArc(142, 8, 3);
  L.stairs(156, 4);
  L.enemy(EType.turtle, 162);
  L.enemy(EType.critter, 166);
  L.finish(174);
  return L;
}

/// 2-1  Canyon dawn - the first moving platforms.
Level _level5() {
  final Level L = Level(4, 'Canyon Dawn', 1, 190);
  L.ground(0, 190);
  L.enemy(EType.critter, 18);
  L.enemy(EType.turtle, 24);
  L.qs(14, 9, Content.heart);
  L.gap(32, 38);
  L.platform(32.5, 12, tiles: 3, rx: 1.4, speed: 1.5);
  L.coinArc(32, 9, 6);
  L.ground(43, 53, top: 12);
  L.enemy(EType.critter, 46, row: 12);
  L.enemy(EType.critter, 49, row: 12);
  L.bricks(44, 8, 1);
  L.qs(45, 8, Content.heart);
  L.bricks(46, 8, 1);
  L.gap(58, 65);
  L.platform(58.5, 11, tiles: 3, rx: 1.8, speed: 1.4);
  L.coinArc(58, 8, 7);
  L.enemy(EType.turtle, 70);
  L.spikes(75, 3);
  L.coinArc(74, 9, 5);
  L.checkpoint(81);
  L.enemy(EType.critter, 85);
  L.enemy(EType.critter, 87);
  L.pipe(91, 3);
  L.gap(95, 103);
  L.platform(95.5, 11, tiles: 3, rx: 2.2, speed: 1.3);
  L.platform(99.5, 9, tiles: 2, rx: 0, ry: 1.2, speed: 1.8);
  L.coinArc(95, 7, 8);
  L.enemy(EType.turtle, 108);
  L.enemy(EType.turtle, 112);
  L.multiBrick(116, 9, 8);
  L.bricks(115, 9, 1);
  L.bricks(117, 9, 1);
  L.stairs(122, 4);
  L.gap(126, 132);
  L.stairs(132, 4, up: false);
  L.platform(126.5, 10, tiles: 3, rx: 1.3, speed: 1.6);
  L.coinArc(126, 7, 6);
  L.enemy(EType.critter, 142);
  L.enemy(EType.critter, 145);
  L.enemy(EType.critter, 148);
  L.enemy(EType.spiny, 153);
  L.qs(150, 9, Content.heart);
  L.pipe(158, 2);
  L.pipe(163, 3);
  L.enemy(EType.turtle, 168);
  L.finish(178);
  return L;
}

/// 2-2  Mesa run - vertical lifts and spiky floors.
Level _level6() {
  final Level L = Level(5, 'Mesa Run', 1, 195);
  L.ground(0, 195);
  L.enemy(EType.critter, 15);
  L.enemy(EType.critter, 18);
  L.enemy(EType.turtle, 22);
  L.ground(27, 37, top: 11);
  L.enemy(EType.spiny, 31, row: 11);
  L.qs(30, 7, Content.heart);
  L.coinRow(28, 9, 8);
  L.gap(42, 48);
  L.platform(42.5, 11, tiles: 3, rx: 1.4, speed: 1.7);
  L.coinArc(42, 8, 6);
  L.spikes(55, 4);
  L.spikes(62, 4);
  L.coinArc(54, 9, 6);
  L.coinArc(61, 9, 6);
  L.bricks(58, 10, 2);
  L.enemy(EType.turtle, 68);
  L.enemy(EType.turtle, 71);
  L.checkpoint(76);
  L.gap(80, 88);
  L.platform(80.5, 10, tiles: 3, rx: 0, ry: 1.6, speed: 1.5);
  L.platform(84.5, 10, tiles: 3, rx: 0, ry: 1.6, speed: 1.5, phase: 3.14);
  L.coinArc(80, 6, 8);
  L.enemy(EType.critter, 93);
  L.enemy(EType.critter, 95);
  L.enemy(EType.critter, 97);
  L.enemy(EType.critter, 99);
  L.qs(96, 9, Content.heart);
  L.pipe(103, 3);
  L.pipe(108, 3);
  L.enemy(EType.spiny, 105);
  L.gap(113, 121);
  L.platform(113.5, 12, tiles: 3, rx: 1.8, speed: 1.9);
  L.platform(117.5, 10, tiles: 2, rx: 1.2, ry: 0.8, speed: 1.4);
  L.coinArc(113, 8, 8);
  L.spikes(127, 3);
  L.spikes(133, 3);
  L.spikes(139, 3);
  L.coinArc(126, 9, 5);
  L.coinArc(132, 9, 5);
  L.coinArc(138, 9, 5);
  L.bricks(130, 10, 2);
  L.bricks(136, 10, 2);
  L.enemy(EType.turtle, 147);
  L.enemy(EType.spiny, 151);
  L.multiBrick(155, 9, 10);
  L.bricks(154, 9, 1);
  L.bricks(156, 9, 1);
  L.stairs(162, 5);
  L.gap(167, 172);
  L.stairs(172, 5, up: false);
  L.platform(167.3, 9, tiles: 3, rx: 1.0, speed: 2.0);
  L.coinArc(167, 6, 5);
  L.enemy(EType.critter, 181);
  L.finish(184);
  return L;
}

/// 2-3  Sunset cliffs - the long one.
Level _level7() {
  final Level L = Level(6, 'Sunset Cliffs', 1, 215);
  L.ground(0, 215);
  L.enemy(EType.critter, 14);
  L.enemy(EType.critter, 16);
  L.qs(10, 9, Content.heart);
  L.gap(24, 31);
  L.platform(24.4, 11, tiles: 3, rx: 1.6, speed: 1.8);
  L.coinArc(24, 8, 7);
  L.enemy(EType.turtle, 36);
  L.enemy(EType.spiny, 40);
  L.ground(46, 58, top: 11);
  L.enemy(EType.critter, 49, row: 11);
  L.enemy(EType.turtle, 54, row: 11);
  L.bricks(48, 7, 3);
  L.qs(51, 7, Content.heart);
  L.coinRow(47, 9, 8);
  L.gap(63, 72);
  L.platform(63.5, 11, tiles: 2, rx: 1.4, speed: 1.6);
  L.platform(67.5, 9, tiles: 2, rx: 1.0, ry: 1.2, speed: 1.9, phase: 1.5);
  L.platform(70.0, 11, tiles: 2, rx: 0.6, speed: 2.0, phase: 3.0);
  L.coinArc(63, 7, 9);
  L.checkpoint(76);
  L.spikes(80, 3);
  L.spikes(86, 3);
  L.coinArc(79, 9, 5);
  L.coinArc(85, 9, 5);
  L.enemy(EType.critter, 92);
  L.enemy(EType.critter, 94);
  L.enemy(EType.critter, 96);
  L.enemy(EType.turtle, 99);
  L.pipe(103, 2);
  L.pipe(107, 3);
  L.pipe(111, 3);
  L.enemy(EType.spiny, 109);
  L.gap(116, 124);
  L.platform(116.5, 10, tiles: 3, rx: 0, ry: 1.8, speed: 1.6);
  L.platform(121.0, 10, tiles: 3, rx: 0, ry: 1.8, speed: 1.6, phase: 3.14);
  L.coinArc(116, 6, 8);
  L.enemy(EType.turtle, 130);
  L.enemy(EType.turtle, 134);
  L.enemy(EType.spiny, 138);
  L.qs(133, 9, Content.heart);
  L.ground(144, 156, top: 10);
  L.enemy(EType.critter, 147, row: 10);
  L.enemy(EType.critter, 150, row: 10);
  L.coinRow(145, 7, 10);
  L.stairs(160, 4);
  L.gap(164, 170);
  L.platform(164.2, 11, tiles: 3, rx: 1.4, speed: 2.1);
  L.coinArc(164, 8, 6);
  L.enemy(EType.critter, 175);
  L.enemy(EType.critter, 177);
  L.enemy(EType.turtle, 181);
  L.multiBrick(186, 9, 10);
  L.bricks(185, 9, 1);
  L.bricks(187, 9, 1);
  L.spikes(192, 2);
  L.spikes(196, 2);
  L.spikes(200, 2);
  L.coinArc(191, 9, 4);
  L.coinArc(195, 9, 4);
  L.coinArc(199, 9, 4);
  L.finish(206);
  return L;
}

/// 3-1  Castle gates - lava, firebars, stone halls.
Level _level8() {
  final Level L = Level(7, 'Castle Gates', 2, 200);
  L.ground(0, 200);
  L.ceiling(20, 60, 2);
  L.ceiling(90, 130, 2);
  L.qs(12, 9, Content.heart);
  L.enemy(EType.critter, 17);
  L.enemy(EType.spiny, 24);
  L.lavaPit(30, 34);
  L.coinArc(30, 10, 4);
  L.firebar(40, 9, 4, speed: 1.4);
  L.coinRow(38, 12, 5);
  L.enemy(EType.turtle, 46);
  L.lavaPit(52, 57);
  L.platform(52.4, 12, tiles: 2, rx: 1.4, speed: 1.7);
  L.coinArc(52, 9, 5);
  L.enemy(EType.critter, 63);
  L.enemy(EType.critter, 65);
  L.checkpoint(68);
  L.blocks(72, 10, 3, type: Tl.stone);
  L.coinRow(72, 8, 3);
  L.firebar(78, 8, 5, speed: 1.2, angle: 1.0);
  L.lavaPit(84, 89);
  L.platform(84.4, 12, tiles: 3, rx: 1.0, speed: 1.9);
  L.coinArc(84, 9, 5);
  L.enemy(EType.spiny, 96);
  L.enemy(EType.spiny, 100);
  L.firebar(104, 9, 4, speed: -1.6);
  L.firebar(112, 9, 4, speed: 1.6);
  L.qs(108, 9, Content.heart);
  L.enemy(EType.turtle, 118);
  L.enemy(EType.turtle, 121);
  L.lavaPit(126, 130);
  L.bricks(127, 10, 2);
  L.coinArc(126, 9, 4);
  L.stairs(136, 4);
  L.lavaPit(140, 146);
  L.stairs(146, 4, up: false);
  L.platform(140.2, 10, tiles: 2, rx: 1.4, speed: 2.0);
  L.coinArc(140, 7, 6);
  L.firebar(156, 8, 5, speed: 1.3);
  L.enemy(EType.critter, 162);
  L.enemy(EType.critter, 164);
  L.spikes(168, 3);
  L.coinArc(167, 9, 5);
  L.enemy(EType.turtle, 175);
  L.finish(188);
  return L;
}

/// 3-2  Dungeon dash - lava jumpers and moving stones.
Level _level9() {
  final Level L = Level(8, 'Dungeon Dash', 2, 215);
  L.ground(0, 215);
  L.ceiling(0, 215, 1);
  L.enemy(EType.critter, 15);
  L.enemy(EType.spiny, 19);
  L.qs(11, 9, Content.heart);
  L.lavaPit(26, 33);
  L.platform(26.5, 12, tiles: 3, rx: 1.6, speed: 1.8);
  L.jumper(29);
  L.coinArc(26, 9, 7);
  L.firebar(40, 9, 4, speed: 1.6);
  L.firebar(46, 8, 5, speed: -1.4);
  L.coinRow(40, 12, 7);
  L.enemy(EType.turtle, 54);
  L.lavaPit(60, 72);
  L.platform(60.5, 12, tiles: 2, rx: 1.0, speed: 1.9);
  L.platform(64.5, 10, tiles: 2, rx: 0, ry: 1.4, speed: 1.7);
  L.platform(68.5, 12, tiles: 2, rx: 1.0, speed: 1.9, phase: 2.0);
  L.jumper(63);
  L.jumper(67);
  L.coinArc(60, 8, 12);
  L.checkpoint(76);
  L.enemy(EType.spiny, 80);
  L.enemy(EType.critter, 84);
  L.enemy(EType.critter, 86);
  L.firebar(92, 9, 5, speed: 1.5);
  L.spikes(98, 4);
  L.coinArc(97, 9, 6);
  L.lavaPit(106, 113);
  L.blocks(107, 10, 1, type: Tl.stone);
  L.blocks(110, 9, 1, type: Tl.stone);
  L.jumper(108);
  L.jumper(111);
  L.coinArc(106, 8, 7);
  L.enemy(EType.turtle, 118);
  L.enemy(EType.turtle, 121);
  L.qs(120, 9, Content.heart);
  L.firebar(128, 9, 4, speed: 1.8);
  L.firebar(134, 9, 4, speed: -1.8);
  L.firebar(140, 9, 4, speed: 1.8);
  L.coinRow(128, 12, 14);
  L.lavaPit(148, 160);
  L.platform(148.5, 12, tiles: 2, rx: 0.8, speed: 2.0);
  L.platform(152.5, 10, tiles: 2, rx: 0, ry: 1.6, speed: 1.8);
  L.platform(156.5, 12, tiles: 2, rx: 0.8, speed: 2.0, phase: 1.5);
  L.jumper(151);
  L.jumper(155);
  L.jumper(159);
  L.coinArc(148, 8, 12);
  L.enemy(EType.spiny, 166);
  L.enemy(EType.spiny, 170);
  L.enemy(EType.critter, 174);
  L.stairs(180, 5);
  L.lavaPit(185, 190);
  L.stairs(190, 5, up: false);
  L.platform(185.3, 9, tiles: 3, rx: 0.8, speed: 2.2);
  L.coinArc(185, 6, 5);
  L.enemy(EType.turtle, 198);
  L.finish(205);
  return L;
}

/// 3-3  The grand finale - the bridge, the boss, and the Princess.
Level _level10() {
  final Level L = Level(9, 'Love Castle', 2, 175);
  L.ground(0, 175);
  L.ceiling(8, 58, 2);
  L.qs(10, 9, Content.heart);
  L.enemy(EType.critter, 16);
  L.enemy(EType.critter, 19);
  L.firebar(26, 9, 4, speed: 1.5);
  L.lavaPit(32, 37);
  L.platform(32.4, 12, tiles: 3, rx: 1.0, speed: 1.8);
  L.coinArc(32, 9, 5);
  L.enemy(EType.turtle, 42);
  L.enemy(EType.spiny, 46);
  L.checkpoint(50);
  L.qs(52, 9, Content.heart);
  L.firebar(60, 9, 5, speed: -1.4);
  L.lavaPit(66, 73);
  L.platform(66.4, 12, tiles: 2, rx: 1.4, speed: 1.9);
  L.jumper(69);
  L.coinArc(66, 9, 7);
  L.stairs(78, 3);
  L.stairs(81, 3, up: false);
  L.enemy(EType.critter, 90);
  L.enemy(EType.critter, 92);
  L.enemy(EType.spiny, 95);
  L.checkpoint(99);
  L.qs(101, 9, Content.heart);
  L.coinRow(100, 7, 5);
  // The bridge to the Princess: lava below, boss on top.
  L.gap(106, 138);
  L.bossArena(106, 138);
  L.firebar(120, 8, 3, speed: 1.3);
  L.coinRow(112, 10, 3);
  L.coinRow(124, 10, 3);
  L.princessX = 160 * kTile;
  L.flagX = -1;
  return L;
}

// ---------------------------------------------------------------------------
// 5. ENTITIES + GAME ENGINE
// ---------------------------------------------------------------------------

enum Phase { title, intro, playing, dying, clearing, levelClear, gameOver, ending, finale }

class Body {
  double x, y, w, h;
  double vx = 0, vy = 0;
  bool onGround = false;
  bool hitWall = false;
  bool hitCeil = false;
  int bumpC = -1, bumpR = -1;
  Body(this.x, this.y, this.w, this.h);
  double get right => x + w;
  double get bottom => y + h;
  double get cx => x + w / 2;
  double get cy => y + h / 2;
  bool overlaps(Body o) => x < o.right && right > o.x && y < o.bottom && bottom > o.y;
}

class MovingPlatform {
  final double ox, oy, rx, ry, speed, phase, w;
  double x, y;
  double dx = 0, dy = 0;
  static const double h = 8;

  MovingPlatform(PlatSpawn s)
      : ox = s.x * kTile,
        oy = s.y * kTile,
        rx = s.rx * kTile,
        ry = s.ry * kTile,
        speed = s.speed,
        phase = s.phase,
        w = s.tiles * kTile,
        x = s.x * kTile + math.sin(s.phase) * s.rx * kTile,
        y = s.y * kTile + math.sin(s.phase) * s.ry * kTile;

  void update(double t) {
    final double s = math.sin(t * speed + phase);
    final double nx = ox + s * rx;
    final double ny = oy + s * ry;
    dx = nx - x;
    dy = ny - y;
    x = nx;
    y = ny;
  }
}

class FireBar {
  final double px, py, speed;
  final int balls;
  double angle;
  FireBar(BarSpawn s)
      : px = s.px,
        py = s.py,
        speed = s.speed,
        balls = s.balls,
        angle = s.angle;

  void update() {
    angle += speed * kStep;
  }

  Offset ball(int i) => Offset(px + math.cos(angle) * (i + 1) * 8.0, py + math.sin(angle) * (i + 1) * 8.0);
}

class Player extends Body {
  bool facingRight = true;
  int coyote = 0;
  int jumpBuf = 0;
  int invuln = 0;
  bool jumping = false;
  bool cheering = false;
  bool dead = false;
  bool hidden = false;
  int hp = 1;
  double anim = 0;
  MovingPlatform? riding;
  Player(double x, double y) : super(x, y, 10, 22);
}

class Enemy extends Body {
  EType type;
  int dir = -1;
  bool active = false;
  bool knocked = false;
  bool remove = false;
  bool shellMoving = false;
  int squish = 0;
  int hp = 1;
  int invuln = 0;
  int grace = 0;
  int timer = 0;
  int shootT = 0;
  double baseY = 0;
  double anim = 0;
  Enemy(this.type, double x, double y, double w, double h) : super(x, y, w, h);
}

class Coin {
  final double x, y;
  bool taken = false;
  Coin(this.x, this.y);
}

class Pickup {
  final double x;
  final double startY;
  double y;
  int t = 0;
  bool taken = false;
  Pickup(this.x, this.y) : startY = y;
}

class PopCoin {
  double x, y, vy;
  int t = 0;
  PopCoin(this.x, this.y, this.vy);
}

class Bump {
  final int c, r;
  int t = 0;
  Bump(this.c, this.r);
}

class FireShot {
  double x, y, vx;
  FireShot(this.x, this.y, this.vx);
}

class Particle {
  double x, y, vx, vy, gravity;
  double life, maxLife, size;
  Color color;
  bool heart;
  double sway;
  Particle(this.x, this.y, this.vx, this.vy, this.life, this.color,
      {this.gravity = 0.0, this.size = 2, this.heart = false, this.sway = 0})
      : maxLife = life;
}

class GameEngine extends ChangeNotifier {
  GameEngine(this.audio) {
    _loadLevel(0);
  }

  final ArcadeAudio audio;
  final ValueNotifier<Phase> phase = ValueNotifier<Phase>(Phase.title);
  final ValueNotifier<bool> paused = ValueNotifier<bool>(false);
  final math.Random _rng = math.Random(7);

  // ---- world state ----
  late Level level;
  late Player player;
  List<Enemy> enemies = <Enemy>[];
  List<Coin> coinList = <Coin>[];
  List<Pickup> pickups = <Pickup>[];
  List<PopCoin> popCoins = <PopCoin>[];
  List<Bump> bumps = <Bump>[];
  List<MovingPlatform> platforms = <MovingPlatform>[];
  List<FireBar> bars = <FireBar>[];
  List<FireShot> shots = <FireShot>[];
  List<Particle> particles = <Particle>[];

  // ---- progress ----
  int levelIndex = 0;
  int lives = 5;
  int coins = 0; // wallet (0..99)
  int totalCoins = 0; // all coins collected
  int score = 0;
  int levelCoinsGot = 0;
  int levelCoinTotal = 0;
  bool cpActive = false;
  bool bossDefeated = false;
  int _snapCoins = 0, _snapTotal = 0, _snapScore = 0;

  // ---- input ----
  bool inLeft = false, inRight = false, inJump = false, inRun = false;
  bool _jumpPrev = false;

  // ---- timing / camera ----
  double acc = 0;
  double time = 0;
  int frame = 0;
  double camX = 0;
  double viewW = 427;
  int introT = 0;
  int dieT = 0;
  int clearStage = 0;
  int clearT = 0;
  double flagDrop = 0;
  int endT = 0;
  int arriveT = -1;
  int shake = 0;

  // ------------------------------------------------------------------ setup
  double get speedMult => <double>[1.0, 1.35, 1.6][level.theme];

  Enemy _makeEnemy(EnemySpawn s) {
    switch (s.type) {
      case EType.critter:
        return Enemy(EType.critter, s.x + 1, s.y - 14, 14, 14);
      case EType.turtle:
        return Enemy(EType.turtle, s.x + 2, s.y - 15, 12, 15);
      case EType.spiny:
        return Enemy(EType.spiny, s.x + 1, s.y - 10, 14, 10);
      case EType.jumper:
        final Enemy e = Enemy(EType.jumper, s.x + 2, s.y - 12, 12, 12);
        e.baseY = s.y;
        e.timer = 30 + _rng.nextInt(80);
        return e;
      case EType.boss:
        final Enemy e = Enemy(EType.boss, s.x, s.y - 28, 26, 28);
        e.hp = 3;
        e.timer = 90;
        e.shootT = 120;
        return e;
      case EType.shell:
        return Enemy(EType.shell, s.x + 2, s.y - 9, 12, 9);
    }
  }

  void _loadLevel(int i, {bool atCheckpoint = false}) {
    levelIndex = i;
    level = buildLevel(i);
    inLeft = false;
    inRight = false;
    inJump = false;
    inRun = false;
    _jumpPrev = false;
    if (!atCheckpoint) cpActive = false;
    final double cpX = (atCheckpoint && cpActive) ? level.cpX : -1.0;
    enemies = <Enemy>[];
    for (final EnemySpawn s in level.enemies) {
      if (cpX >= 0 && s.x < cpX) continue;
      enemies.add(_makeEnemy(s));
    }
    coinList = <Coin>[];
    for (final Offset c in level.coins) {
      if (cpX >= 0 && c.dx < cpX) continue;
      coinList.add(Coin(c.dx, c.dy));
    }
    if (cpX >= 0) {
      for (int r = 0; r < kRows; r++) {
        for (int c = 0; c < level.cols; c++) {
          if (c * kTile >= cpX) break;
          final int t = level.tiles[r][c];
          final int key = r * 10000 + c;
          if (t == Tl.qblock) {
            level.tiles[r][c] = Tl.used;
            level.contents.remove(key);
          } else if (t == Tl.brick && level.contents.containsKey(key)) {
            level.contents.remove(key);
          }
        }
      }
    }
    pickups = <Pickup>[];
    popCoins = <PopCoin>[];
    bumps = <Bump>[];
    shots = <FireShot>[];
    particles = <Particle>[];
    platforms = level.platforms.map((PlatSpawn s) => MovingPlatform(s)).toList();
    bars = level.bars.map((BarSpawn s) => FireBar(s)).toList();
    final int hp = (atCheckpoint) ? 1 : (levelIndex == 0 ? 1 : player.hp);
    player = Player(cpX >= 0 ? cpX : level.startX, kGroundY - 22 - (cpX >= 0 ? 2 : 0));
    player.hp = hp;
    final double maxCam = math.max(0.0, level.widthPx - viewW);
    camX = clampD(player.cx - viewW * 0.4, 0, maxCam);
    levelCoinsGot = 0;
    levelCoinTotal = level.coins.length;
    flagDrop = 0;
    bossDefeated = false;
    endT = 0;
    arriveT = -1;
    clearStage = 0;
    clearT = 0;
    shake = 0;
    _snapCoins = coins;
    _snapTotal = totalCoins;
    _snapScore = score;
  }

  String get musicKey => 'music${level.theme + 1}';

  /// Loads a level without any intro (used for previews / debugging).
  void loadLevelForPreview(int i) {
    _loadLevel(i);
    phase.value = Phase.playing;
  }

  void startGame() {
    lives = 5;
    coins = 0;
    totalCoins = 0;
    score = 0;
    _beginLevel(0);
    audio.play('start');
  }

  void _beginLevel(int i) {
    paused.value = false;
    _loadLevel(i);
    introT = 0;
    phase.value = Phase.intro;
    audio.stopMusic();
  }

  void nextLevel() {
    if (levelIndex + 1 >= kLevelCount) {
      return;
    }
    _beginLevel(levelIndex + 1);
  }

  void retryAfterGameOver() {
    lives = 5;
    coins = _snapCoins;
    totalCoins = _snapTotal;
    score = _snapScore;
    cpActive = false;
    _beginLevel(levelIndex);
  }

  void goToTitle() {
    audio.stopMusic();
    paused.value = false;
    _loadLevel(0);
    phase.value = Phase.title;
  }

  void replayFromStart() {
    startGame();
  }

  void togglePause() {
    if (phase.value != Phase.playing) return;
    paused.value = !paused.value;
    if (paused.value) {
      audio.pauseMusic();
      inLeft = false;
      inRight = false;
      inJump = false;
      inRun = false;
    } else {
      audio.resumeMusic();
    }
    notifyListeners();
  }

  void restartLevelFromPause() {
    paused.value = false;
    cpActive = false;
    coins = _snapCoins;
    totalCoins = _snapTotal;
    score = _snapScore;
    _beginLevel(levelIndex);
  }

  // ----------------------------------------------------------------- ticking
  void tick(double dt) {
    if (dt > 0.1) dt = 0.1;
    if (paused.value) {
      return;
    }
    acc += dt;
    int guard = 0;
    while (acc >= kStep && guard < 5) {
      _step();
      acc -= kStep;
      guard++;
    }
    notifyListeners();
  }

  void _step() {
    frame++;
    time += kStep;
    _updateParticles();
    for (final Bump b in bumps) {
      b.t++;
    }
    bumps.removeWhere((Bump b) => b.t > 10);
    if (shake > 0) shake--;
    switch (phase.value) {
      case Phase.playing:
        _stepPlaying();
        break;
      case Phase.intro:
        introT++;
        if (introT > 130) {
          phase.value = Phase.playing;
          audio.playMusic(musicKey);
        }
        break;
      case Phase.dying:
        _stepDying();
        break;
      case Phase.clearing:
        _stepClearing();
        break;
      case Phase.ending:
      case Phase.finale:
        _stepEnding();
        break;
      case Phase.title:
      case Phase.levelClear:
      case Phase.gameOver:
        break;
    }
  }

  // -------------------------------------------------------- tile collision
  void _moveX(Body b, double dx) {
    b.hitWall = false;
    if (dx == 0) return;
    b.x += dx;
    final int r0 = (b.y / kTile).floor();
    final int r1 = ((b.bottom - 0.01) / kTile).floor();
    if (dx > 0) {
      final int c = ((b.right - 0.001) / kTile).floor();
      for (int r = r0; r <= r1; r++) {
        if (Tl.solid(level.tileAt(c, r))) {
          b.x = c * kTile - b.w;
          b.hitWall = true;
          break;
        }
      }
    } else {
      final int c = (b.x / kTile).floor();
      for (int r = r0; r <= r1; r++) {
        if (Tl.solid(level.tileAt(c, r))) {
          b.x = (c + 1) * kTile;
          b.hitWall = true;
          break;
        }
      }
    }
  }

  void _moveY(Body b, double dy) {
    b.onGround = false;
    b.hitCeil = false;
    b.bumpC = -1;
    b.bumpR = -1;
    b.y += dy;
    final int c0 = (b.x / kTile).floor();
    final int c1 = ((b.right - 0.001) / kTile).floor();
    if (dy >= 0) {
      final int r = (b.bottom / kTile).floor();
      for (int c = c0; c <= c1; c++) {
        if (Tl.solid(level.tileAt(c, r))) {
          b.y = r * kTile - b.h;
          b.vy = 0;
          b.onGround = true;
          break;
        }
      }
    } else {
      final int r = (b.y / kTile).floor();
      double best = 0;
      for (int c = c0; c <= c1; c++) {
        if (Tl.solid(level.tileAt(c, r))) {
          final double ov = math.min(b.right, (c + 1) * kTile) - math.max(b.x, c * kTile);
          if (ov > best) {
            best = ov;
            b.bumpC = c;
            b.bumpR = r;
          }
        }
      }
      if (best > 0) {
        b.y = (b.bumpR + 1) * kTile;
        b.vy = 0.4;
        b.hitCeil = true;
      }
    }
  }

  // ------------------------------------------------------------- playing
  void _stepPlaying() {
    for (final MovingPlatform mp in platforms) {
      mp.update(time);
      if (player.riding == mp) {
        _moveX(player, mp.dx);
        player.y = mp.y - player.h;
      }
    }
    for (final FireBar fb in bars) {
      fb.update();
    }
    _updatePlayer();
    if (phase.value != Phase.playing) return;
    _updateEnemies();
    _updateShots();
    _updateItems();
    _checkHazards();
    if (phase.value != Phase.playing) return;
    _checkGoals();
    _updateCamera();
  }

  void _updateCamera() {
    final double maxCam = math.max(0.0, level.widthPx - viewW);
    final double target = player.cx - viewW * 0.40;
    if (target > camX) camX = target;
    camX = clampD(camX, 0, maxCam);
  }

  void _updatePlayer() {
    final Player p = player;
    final MovingPlatform? wasRiding = p.riding;
    p.riding = null;
    if (p.invuln > 0) p.invuln--;

    final int dirIn = (inRight ? 1 : 0) - (inLeft ? 1 : 0);
    final double maxV = inRun ? 2.4 : 1.5;
    double a = p.onGround ? 0.14 : 0.09;
    if (dirIn == 0) a = p.onGround ? 0.12 : 0.02;
    if (dirIn != 0) p.facingRight = dirIn > 0;
    final double target = dirIn * maxV;
    if (p.vx < target) {
      p.vx = math.min(target, p.vx + a * ((p.vx < 0 && dirIn > 0) ? 1.8 : 1.0));
    } else if (p.vx > target) {
      p.vx = math.max(target, p.vx - a * ((p.vx > 0 && dirIn < 0) ? 1.8 : 1.0));
    }

    // jump buffering + coyote time
    if (inJump && !_jumpPrev) {
      p.jumpBuf = 7;
    } else if (p.jumpBuf > 0) {
      p.jumpBuf--;
    }
    _jumpPrev = inJump;
    if (p.onGround) {
      p.coyote = 6;
    } else if (p.coyote > 0) {
      p.coyote--;
    }
    if (p.jumpBuf > 0 && p.coyote > 0) {
      p.vy = -6.4 - p.vx.abs() * 0.15;
      p.jumping = true;
      p.jumpBuf = 0;
      p.coyote = 0;
      p.onGround = false;
      audio.play('jump', volume: 0.55);
    }
    // variable jump height
    if (p.jumping) {
      if (!inJump && p.vy < -2.4) {
        p.vy = -2.4;
        p.jumping = false;
      } else if (p.vy >= 0) {
        p.jumping = false;
      }
    }
    final double g = (p.vy < 0 && inJump) ? 0.30 : 0.40;
    p.vy = math.min(7.8, p.vy + g);

    final double prevBottom = p.bottom;
    _moveX(p, p.vx);
    if (p.hitWall) p.vx = 0;
    if (p.x < camX) {
      p.x = camX;
      if (p.vx < 0) p.vx = 0;
    }
    _moveY(p, p.vy);
    if (p.hitCeil && p.bumpC >= 0) {
      _bumpTile(p.bumpC, p.bumpR);
    }
    // landing on moving platforms
    if (p.vy >= 0 && !p.onGround) {
      for (final MovingPlatform mp in platforms) {
        if (p.right > mp.x + 2 &&
            p.x < mp.x + mp.w - 2 &&
            p.bottom >= mp.y &&
            prevBottom <= mp.y + 4 + math.max(0.0, mp.dy)) {
          p.y = mp.y - p.h;
          p.vy = 0;
          p.onGround = true;
          p.riding = mp;
          break;
        }
      }
    }
    if (p.onGround) p.jumping = false;
    if (wasRiding != null && p.riding == null && !p.onGround && p.vy >= 0) {
      p.coyote = math.max(p.coyote, 3);
    }
    p.anim += p.vx.abs() * 0.09 + 0.02;
  }

  // --------------------------------------------------------------- blocks
  void _bumpTile(int c, int r) {
    final int t = level.tileAt(c, r);
    if (t != Tl.brick && t != Tl.qblock && t != Tl.used) {
      audio.play('bump', volume: 0.4);
      return;
    }
    bumps.add(Bump(c, r));
    final int key = r * 10000 + c;
    final BlockContent? content = level.contents[key];
    if (content != null) {
      switch (content.kind) {
        case Content.coin:
        case Content.multi:
          _popCoin(c, r);
          break;
        case Content.heart:
          pickups.add(Pickup(c * kTile + 8, r * kTile + 8));
          audio.play('item');
          break;
      }
      content.count--;
      if (content.count <= 0) {
        level.contents.remove(key);
        level.tiles[r][c] = Tl.used;
      }
    } else {
      audio.play('bump');
    }
    // knock enemies standing on the block
    for (final Enemy e in enemies) {
      if (e.knocked || e.type == EType.boss) continue;
      final bool above = (e.bottom - r * kTile).abs() < 5;
      final bool overlapX = e.right > c * kTile && e.x < (c + 1) * kTile;
      if (above && overlapX) {
        _knock(e, (e.cx < c * kTile + 8) ? -1 : 1);
      }
    }
  }

  void _popCoin(int c, int r) {
    popCoins.add(PopCoin(c * kTile + 8, r * kTile - 4, -6.0));
    _addCoin(1);
    score += 100;
    audio.play('coin');
  }

  void _addCoin(int n) {
    coins += n;
    totalCoins += n;
    levelCoinsGot += n;
    if (coins >= 100) {
      coins -= 100;
      lives++;
      audio.play('oneup');
    }
  }

  void _knock(Enemy e, int dir) {
    e.knocked = true;
    e.vy = -4.0;
    e.vx = dir * 1.3;
    score += 200;
    audio.play('kick');
  }

  // --------------------------------------------------------------- enemies
  bool _near(Enemy e) => e.right > camX - 120 && e.x < camX + viewW + 48;

  void _updateEnemies() {
    final Player p = player;
    for (final Enemy e in enemies) {
      if (e.remove) continue;
      if (e.knocked) {
        e.vy += 0.3;
        e.y += e.vy;
        e.x += e.vx;
        if (e.y > kViewH + 60) e.remove = true;
        continue;
      }
      if (e.squish > 0) {
        e.squish--;
        if (e.squish == 0) e.remove = true;
        continue;
      }
      if (!e.active) {
        if (e.x < camX + viewW + 32 && e.right > camX - 32) {
          e.active = true;
        } else {
          continue;
        }
      }
      if (!_near(e)) continue;
      e.anim += kStep;
      if (e.invuln > 0) e.invuln--;
      switch (e.type) {
        case EType.critter:
        case EType.spiny:
        case EType.turtle:
          _walkEnemy(e);
          break;
        case EType.shell:
          _shellEnemy(e);
          break;
        case EType.jumper:
          _jumperEnemy(e);
          break;
        case EType.boss:
          _bossEnemy(e);
          break;
      }
      if (e.remove || e.knocked) continue;
      _playerVsEnemy(p, e);
      if (phase.value != Phase.playing) return;
    }
    enemies.removeWhere((Enemy e) => e.remove);
  }

  void _walkEnemy(Enemy e) {
    final double base = e.type == EType.critter ? 0.55 : (e.type == EType.turtle ? 0.5 : 0.6);
    final double sp = base * speedMult;
    if (e.onGround && e.type != EType.critter) {
      final int col = e.dir > 0 ? ((e.right + 2) / kTile).floor() : ((e.x - 2) / kTile).floor();
      final int row = ((e.bottom + 2) / kTile).floor();
      if (!Tl.solid(level.tileAt(col, row))) e.dir = -e.dir;
    }
    e.vx = e.dir * sp;
    e.vy = math.min(7.0, e.vy + 0.3);
    _moveX(e, e.vx);
    if (e.hitWall) e.dir = -e.dir;
    _moveY(e, e.vy);
    if (e.onGround) e.vy = 0;
    final int cr = ((e.bottom - 2) / kTile).floor();
    if (Tl.isLava(level.tileAt((e.cx / kTile).floor(), cr)) || e.y > kViewH + 30) {
      e.remove = true;
    }
  }

  void _shellEnemy(Enemy e) {
    if (e.grace > 0) e.grace--;
    e.vy = math.min(7.0, e.vy + 0.3);
    if (e.shellMoving) {
      _moveX(e, e.dir * 4.5);
      if (e.hitWall) {
        e.dir = -e.dir;
        audio.play('bump', volume: 0.4);
      }
      for (final Enemy o in enemies) {
        if (identical(o, e) || o.knocked || o.remove || o.type == EType.boss || o.type == EType.jumper) continue;
        if (o.squish > 0) continue;
        if (e.overlaps(o)) {
          _knock(o, e.dir);
        }
      }
    }
    _moveY(e, e.vy);
    if (e.onGround) e.vy = 0;
    if (e.y > kViewH + 30) e.remove = true;
  }

  void _jumperEnemy(Enemy e) {
    final double rest = e.baseY - e.h;
    if (e.vy == 0 && e.y >= rest - 0.1) {
      e.y = rest;
      e.timer--;
      if (e.timer <= 0) {
        e.vy = -(6.0 + _rng.nextDouble() * 2.2);
        e.timer = 70 + _rng.nextInt(60);
      }
    } else {
      e.vy += 0.22;
      e.y += e.vy;
      if (e.y >= rest && e.vy > 0) {
        e.y = rest;
        e.vy = 0;
      }
    }
  }

  void _bossEnemy(Enemy e) {
    final Player p = player;
    final double rage = (3 - e.hp) * 0.22;
    if (_rng.nextInt(160) == 0) e.dir = p.cx < e.cx ? -1 : 1;
    if ((e.cx - p.cx).abs() > 90) e.dir = p.cx < e.cx ? -1 : 1;
    double vx = e.dir * (0.45 + rage);
    if (e.x < level.bossX0 && vx < 0) vx = 0;
    if (e.right > level.bossX1 && vx > 0) vx = 0;
    e.vx = vx;
    e.vy = math.min(7.0, e.vy + 0.3);
    _moveX(e, e.vx);
    _moveY(e, e.vy);
    if (e.onGround) e.vy = 0;
    e.timer--;
    if (e.timer <= 0 && e.onGround) {
      e.vy = -6.4;
      e.timer = (130 - (rage * 120)).round() + _rng.nextInt(40);
    }
    e.shootT--;
    if (e.shootT <= 0) {
      final int d = p.cx < e.cx ? -1 : 1;
      shots.add(FireShot(e.cx + d * 16, e.y + 10, d * 1.9));
      audio.play('fire');
      e.shootT = (170 - (rage * 130)).round() + _rng.nextInt(50);
    }
  }

  void _updateShots() {
    final Player p = player;
    for (final FireShot s in shots) {
      s.x += s.vx;
    }
    shots.removeWhere((FireShot s) =>
        s.x < camX - 40 ||
        s.x > camX + viewW + 40 ||
        Tl.solid(level.tileAt((s.x / kTile).floor(), (s.y / kTile).floor())));
    for (final FireShot s in shots) {
      if (p.invuln == 0 &&
          !p.dead &&
          s.x + 4 > p.x &&
          s.x - 4 < p.right &&
          s.y + 4 > p.y &&
          s.y - 4 < p.bottom) {
        _hurt();
        break;
      }
    }
  }

  void _playerVsEnemy(Player p, Enemy e) {
    if (!p.overlaps(e)) return;
    final bool stomp = p.vy > 0.3 && (p.bottom - e.y) < (e.type == EType.boss ? 14 : 11);
    switch (e.type) {
      case EType.critter:
        if (stomp) {
          e.squish = 28;
          _bounce();
          score += 100;
          audio.play('stomp');
          _puff(e.cx, e.bottom);
        } else {
          _hurt();
        }
        break;
      case EType.turtle:
        if (stomp) {
          e.type = EType.shell;
          e.y += e.h - 9;
          e.h = 9;
          e.vx = 0;
          e.shellMoving = false;
          e.grace = 10;
          _bounce();
          score += 100;
          audio.play('stomp');
        } else {
          _hurt();
        }
        break;
      case EType.spiny:
      case EType.jumper:
        _hurt();
        break;
      case EType.shell:
        if (!e.shellMoving) {
          if (e.grace > 0 && !stomp) return;
          e.shellMoving = true;
          e.dir = p.cx < e.cx ? 1 : -1;
          e.grace = 14;
          audio.play('kick');
          if (stomp) _bounce();
        } else if (stomp) {
          e.shellMoving = false;
          e.grace = 10;
          _bounce();
          audio.play('stomp');
        } else if (e.grace <= 0) {
          _hurt();
        }
        break;
      case EType.boss:
        if (stomp) {
          if (e.invuln == 0) {
            e.hp--;
            e.invuln = 80;
            audio.play('bosshit');
            shake = 12;
            _puff(e.cx, e.y);
            if (e.hp <= 0) _defeatBoss(e);
          }
          _bounce(strong: true);
        } else if (e.invuln == 0) {
          _hurt();
        }
        break;
    }
  }

  void _defeatBoss(Enemy e) {
    e.knocked = true;
    e.vy = -5;
    e.vx = 0.6;
    bossDefeated = true;
    score += 5000;
    audio.play('boom');
    shake = 40;
    for (final Offset g in level.gateCells) {
      level.tiles[g.dy.toInt()][g.dx.toInt()] = Tl.empty;
      for (int k = 0; k < 3; k++) {
        particles.add(Particle(g.dx * kTile + 8, g.dy * kTile + 8, (_rng.nextDouble() - 0.5) * 3,
            -_rng.nextDouble() * 2, 50, const Color(0xFF9AA0B8),
            gravity: 0.15, size: 3));
      }
    }
    _burst(e.cx, e.cy, count: 40);
  }

  void _bounce({bool strong = false}) {
    player.vy = inJump ? -6.0 : -4.0;
    if (strong) player.vy = -6.8;
    player.jumping = inJump;
    player.onGround = false;
  }

  void _hurt() {
    final Player p = player;
    if (p.invuln > 0 || p.dead || phase.value != Phase.playing) return;
    if (p.hp > 1) {
      p.hp--;
      p.invuln = 120;
      p.vy = -3.6;
      audio.play('hurt');
    } else {
      _die();
    }
  }

  void _die() {
    if (phase.value != Phase.playing) return;
    final Player p = player;
    p.dead = true;
    inLeft = false;
    inRight = false;
    inJump = false;
    inRun = false;
    p.vx = 0;
    p.vy = -6.5;
    p.cheering = false;
    dieT = 0;
    audio.stopMusic();
    audio.play('die');
    phase.value = Phase.dying;
  }

  void _stepDying() {
    dieT++;
    if (dieT > 22) {
      player.vy = math.min(8.0, player.vy + 0.35);
      player.y += player.vy;
    }
    if (dieT > 150) {
      lives--;
      coins = _snapCoins;
      totalCoins = _snapTotal;
      score = _snapScore;
      if (lives <= 0) {
        lives = 0;
        audio.play('gameover');
        phase.value = Phase.gameOver;
      } else {
        _loadLevel(levelIndex, atCheckpoint: true);
        phase.value = Phase.playing;
        audio.playMusic(musicKey);
      }
    }
  }

  // ----------------------------------------------------------- pickups etc.
  void _updateItems() {
    final Player p = player;
    for (final Coin c in coinList) {
      if (c.taken) continue;
      if ((c.x - p.cx).abs() < 11 && c.y > p.y - 4 && c.y < p.bottom + 4) {
        c.taken = true;
        _addCoin(1);
        score += 100;
        audio.play('coin', volume: 0.6);
        for (int i = 0; i < 5; i++) {
          particles.add(Particle(c.x, c.y, (_rng.nextDouble() - 0.5) * 2.4, -_rng.nextDouble() * 2.2, 18,
              const Color(0xFFFFE680),
              gravity: 0.12, size: 2));
        }
      }
    }
    coinList.removeWhere((Coin c) => c.taken);
    for (final Pickup k in pickups) {
      k.t++;
      if (k.t <= 16) {
        k.y = k.startY - 17.0 * (k.t / 16.0);
      }
      if (k.t > 16 &&
          (k.x - p.cx).abs() < 10 &&
          k.y + 4 > p.y &&
          k.y - 4 < p.bottom) {
        k.taken = true;
        if (p.hp < 3) {
          p.hp++;
          audio.play('powerup');
        } else {
          lives++;
          audio.play('oneup');
        }
        score += 1000;
        for (int i = 0; i < 8; i++) {
          particles.add(Particle(k.x, k.y, (_rng.nextDouble() - 0.5) * 3, -_rng.nextDouble() * 2.5, 40,
              const Color(0xFFFF6B8A),
              gravity: -0.02, size: 3, heart: true));
        }
      }
    }
    pickups.removeWhere((Pickup k) => k.taken);
    for (final PopCoin pc in popCoins) {
      pc.vy += 0.4;
      pc.y += pc.vy;
      pc.t++;
    }
    popCoins.removeWhere((PopCoin pc) => pc.t > 28);
  }

  void _checkHazards() {
    final Player p = player;
    if (p.y > kViewH + 8) {
      _die();
      return;
    }
    final int lr = ((p.bottom - 4) / kTile).floor();
    if (Tl.isLava(level.tileAt((p.cx / kTile).floor(), lr))) {
      for (int i = 0; i < 10; i++) {
        particles.add(Particle(p.cx, p.bottom, (_rng.nextDouble() - 0.5) * 3, -_rng.nextDouble() * 4, 30,
            const Color(0xFFFF8A1F),
            gravity: 0.2, size: 2));
      }
      _die();
      return;
    }
    // spikes
    final int sc0 = ((p.x + 2) / kTile).floor();
    final int sc1 = ((p.right - 2) / kTile).floor();
    final int sr = ((p.bottom - 1) / kTile).floor();
    for (int c = sc0; c <= sc1; c++) {
      if (level.tileAt(c, sr) == Tl.spike && p.bottom > sr * kTile + 8) {
        _hurt();
        if (p.invuln > 100) p.vy = -4.5;
        break;
      }
    }
    // fire bars
    for (final FireBar fb in bars) {
      if (fb.px < camX - 80 || fb.px > camX + viewW + 80) continue;
      for (int i = 0; i < fb.balls; i++) {
        final Offset b = fb.ball(i);
        if (b.dx + 4 > p.x && b.dx - 4 < p.right && b.dy + 4 > p.y && b.dy - 4 < p.bottom) {
          _hurt();
          break;
        }
      }
    }
  }

  void _checkGoals() {
    final Player p = player;
    // checkpoint
    if (level.cpX >= 0 && !cpActive && p.x >= level.cpX) {
      cpActive = true;
      _snapCoins = coins;
      _snapTotal = totalCoins;
      _snapScore = score;
      audio.play('checkpoint');
      for (int i = 0; i < 10; i++) {
        particles.add(Particle(level.cpX + 8, kGroundY - 30, (_rng.nextDouble() - 0.5) * 2, -_rng.nextDouble() * 2.2, 50,
            const Color(0xFFFF6B8A),
            gravity: -0.02, size: 3, heart: true));
      }
    }
    // flag
    if (level.flagX >= 0 && p.right >= level.flagX + 6) {
      _startClear();
      return;
    }
    // princess
    if (level.princessX >= 0 && p.right >= level.princessX - 70 && (bossDefeated || level.gateCells.isEmpty)) {
      _startEnding();
    }
  }

  // --------------------------------------------------------- level clear
  void _startClear() {
    final Player p = player;
    audio.stopMusic();
    audio.play('clear');
    phase.value = Phase.clearing;
    clearStage = 0;
    clearT = 0;
    p.vx = 0;
    p.vy = 0;
    p.x = level.flagX + 7 - p.w;
    p.facingRight = true;
    final double h = clampD((kGroundY - p.bottom) / 150.0, 0, 1);
    score += (500 + h * 4500).round();
    inLeft = false;
    inRight = false;
    inJump = false;
    inRun = false;
  }

  void _stepClearing() {
    final Player p = player;
    clearT++;
    switch (clearStage) {
      case 0: // slide down the pole
        p.y += 1.7;
        flagDrop = clampD(flagDrop + 0.012, 0, 1);
        if (p.bottom >= kGroundY) {
          p.y = kGroundY - p.h;
          clearStage = 1;
          clearT = 0;
          flagDrop = 1;
        }
        break;
      case 1: // short pause then walk to the castle
        if (clearT > 25) {
          p.facingRight = true;
          p.vy = math.min(7.0, p.vy + 0.4);
          _moveX(p, 1.3);
          _moveY(p, p.vy);
          p.anim += 0.12;
          final double doorX = level.flagX + 4 * kTile + 40;
          if (p.cx >= doorX) {
            p.hidden = true;
            clearStage = 2;
            clearT = 0;
          }
        }
        break;
      default:
        if (clearT > 50) {
          player.hidden = false;
          phase.value = Phase.levelClear;
        }
        break;
    }
    final double maxCam = math.max(0.0, level.widthPx - viewW);
    if (p.cx - viewW * 0.4 > camX) camX = clampD(p.cx - viewW * 0.4, 0, maxCam);
  }

  // ------------------------------------------------------- anniversary!
  void _startEnding() {
    final Player p = player;
    audio.stopMusic();
    audio.play('clear');
    phase.value = Phase.ending;
    endT = 0;
    arriveT = -1;
    p.vx = 0;
    p.cheering = false;
    inLeft = false;
    inRight = false;
    inJump = false;
    inRun = false;
    shots.clear();
  }

  void _stepEnding() {
    final Player p = player;
    endT++;
    final double stopX = level.princessX - 22 - p.w;
    if (arriveT < 0) {
      p.facingRight = true;
      if (p.x < stopX) {
        p.vx = 1.5;
        p.anim += 0.14;
        _moveX(p, p.vx);
      } else {
        p.vx = 0;
        arriveT = 0;
        p.cheering = true;
        audio.play('powerup');
        _burst(level.princessX - 8, 70, count: 40);
      }
    } else {
      arriveT++;
      if (arriveT == 70) audio.playMusic('love');
    }
    p.vy = math.min(7.8, p.vy + 0.34);
    _moveY(p, p.vy);
    if (arriveT >= 0 && p.onGround && arriveT % 60 == 20) {
      p.vy = -4.6;
    }
    // camera glides to frame the couple
    final double maxCam = math.max(0.0, level.widthPx - viewW);
    final double target = clampD(level.princessX - viewW * 0.55, 0, maxCam);
    camX += (target - camX) * 0.04;
    // hearts
    if (frame % 7 == 0 && arriveT >= 0) {
      final double bx = level.princessX - 10 + (_rng.nextDouble() - 0.5) * 60;
      particles.add(Particle(bx, kGroundY - 30, 0, -0.35 - _rng.nextDouble() * 0.5, 220, const Color(0xFFFF3B5C),
          size: 1.0 + _rng.nextInt(3).toDouble(), heart: true, sway: _rng.nextDouble() * 6.28));
    }
    // fireworks
    if (arriveT >= 20 && arriveT % 38 == 0) {
      final double fx = camX + 40 + _rng.nextDouble() * (viewW - 80);
      _burst(fx, 30 + _rng.nextDouble() * 80);
    }
    if (phase.value == Phase.ending && arriveT > 330) {
      phase.value = Phase.finale;
    }
  }

  static const List<Color> _fwColors = <Color>[
    Color(0xFFFF4D6D),
    Color(0xFFFFD23F),
    Color(0xFF4DD2FF),
    Color(0xFFB36BFF),
    Color(0xFF7CFF6B),
    Color(0xFFFFFFFF),
    Color(0xFFFF9F43),
  ];

  void _burst(double x, double y, {int count = 34}) {
    final Color c1 = _fwColors[_rng.nextInt(_fwColors.length)];
    final Color c2 = _fwColors[_rng.nextInt(_fwColors.length)];
    for (int i = 0; i < count; i++) {
      final double ang = i / count * math.pi * 2;
      final double sp = 0.8 + _rng.nextDouble() * 1.5;
      particles.add(Particle(x, y, math.cos(ang) * sp, math.sin(ang) * sp, 55 + _rng.nextDouble() * 35,
          i.isEven ? c1 : c2,
          gravity: 0.03, size: 2 + _rng.nextInt(2).toDouble()));
    }
    audio.play('firework', volume: 0.5);
  }

  void _puff(double x, double y) {
    for (int i = 0; i < 6; i++) {
      particles.add(Particle(x, y, (_rng.nextDouble() - 0.5) * 2.2, -_rng.nextDouble() * 1.4, 16,
          const Color(0xFFFFFFFF),
          gravity: 0.04, size: 2));
    }
  }

  void _updateParticles() {
    for (final Particle p in particles) {
      p.x += p.vx + (p.heart && p.sway != 0 ? math.sin(p.sway + p.life * 0.07) * 0.35 : 0);
      p.y += p.vy;
      p.vy += p.gravity;
      p.life -= 1;
    }
    particles.removeWhere((Particle p) => p.life <= 0);
    if (particles.length > 500) {
      particles.removeRange(0, particles.length - 500);
    }
  }

  // ------------------------------------------------------------ helpers
  double get flagPoleTop => 48.0;
  double get castleX => level.flagX + 4 * kTile;

  String get worldName {
    switch (level.theme) {
      case 0:
        return 'SUNNY MEADOW';
      case 1:
        return 'SUNSET CANYON';
      default:
        return 'STARLIGHT CASTLE';
    }
  }
}

// ---------------------------------------------------------------------------
// 6. RENDERING
// ---------------------------------------------------------------------------

class ThemePal {
  final List<Color> sky;
  final Color topMain, topHi, topDark, fillA, fillB;
  final Color brick, brickLine, hard, hardHi, hardLo, plat, platDark;
  final int fillStyle; // 0 = checker, 1 = stone bricks
  const ThemePal({
    required this.sky,
    required this.topMain,
    required this.topHi,
    required this.topDark,
    required this.fillA,
    required this.fillB,
    required this.brick,
    required this.brickLine,
    required this.hard,
    required this.hardHi,
    required this.hardLo,
    required this.plat,
    required this.platDark,
    required this.fillStyle,
  });
}

class Pals {
  static const ThemePal meadow = ThemePal(
    sky: <Color>[
      Color(0xFF47B0EE), Color(0xFF55B9F1), Color(0xFF64C2F3), Color(0xFF76CAF5),
      Color(0xFF8AD3F7), Color(0xFFA0DCF9), Color(0xFFB8E6FB),
    ],
    topMain: Color(0xFF58B82E), topHi: Color(0xFF8BE04A), topDark: Color(0xFF2F8A22),
    fillA: Color(0xFFD99A4E), fillB: Color(0xFFC0803A),
    brick: Color(0xFFC25A30), brickLine: Color(0xFF5A2A14),
    hard: Color(0xFFB8763A), hardHi: Color(0xFFE0A060), hardLo: Color(0xFF6E4018),
    plat: Color(0xFFC9A063), platDark: Color(0xFF7A5528),
    fillStyle: 0,
  );
  static const ThemePal canyon = ThemePal(
    sky: <Color>[
      Color(0xFF2B1B5C), Color(0xFF4A2A7A), Color(0xFF7A3A8A), Color(0xFFB84A7A),
      Color(0xFFE8665A), Color(0xFFF4904A), Color(0xFFF9BD5A),
    ],
    topMain: Color(0xFFE0763A), topHi: Color(0xFFF2A65A), topDark: Color(0xFFA8441F),
    fillA: Color(0xFFC4572C), fillB: Color(0xFFA8441F),
    brick: Color(0xFFB8502C), brickLine: Color(0xFF4A200F),
    hard: Color(0xFFC47A3A), hardHi: Color(0xFFF0B070), hardLo: Color(0xFF6A3A18),
    plat: Color(0xFFE8B070), platDark: Color(0xFF8A4A22),
    fillStyle: 0,
  );
  static const ThemePal castle = ThemePal(
    sky: <Color>[
      Color(0xFF05061A), Color(0xFF0A0C28), Color(0xFF10123A), Color(0xFF161A4A),
      Color(0xFF1D2258), Color(0xFF242A66),
    ],
    topMain: Color(0xFF6A6F8A), topHi: Color(0xFF9096B4), topDark: Color(0xFF3A3D58),
    fillA: Color(0xFF4A4E6A), fillB: Color(0xFF3A3D58),
    brick: Color(0xFF8A5A4A), brickLine: Color(0xFF2E1A16),
    hard: Color(0xFF8A8FA8), hardHi: Color(0xFFB8BDD4), hardLo: Color(0xFF4A4D68),
    plat: Color(0xFF9096B4), platDark: Color(0xFF3A3D58),
    fillStyle: 1,
  );
  static const List<ThemePal> all = <ThemePal>[meadow, canyon, castle];
}

/// Procedurally drawn 16x16 tile pictures (cached).
class TileArt {
  static final Map<int, ui.Picture> _cache = <int, ui.Picture>{};

  static ui.Picture get(int t, int theme, int variant) {
    final int key = t * 100 + theme * 10 + variant;
    return _cache.putIfAbsent(key, () => _build(t, theme, variant));
  }

  static void _r(Canvas c, Paint p, Color col, double x, double y, double w, double h) {
    p.color = col;
    c.drawRect(Rect.fromLTWH(x, y, w, h), p);
  }

  static void _stoneBricks(Canvas c, Paint p, Color base, Color line, Color hi) {
    _r(c, p, base, 0, 0, 16, 16);
    for (int i = 0; i < 2; i++) {
      final double y0 = i * 8.0;
      _r(c, p, hi, 0, y0, 16, 1);
      _r(c, p, line, 0, y0 + 7, 16, 1);
      final double vx = i.isEven ? 7.0 : 3.0;
      _r(c, p, line, vx, y0, 1, 7);
      if (i.isOdd) _r(c, p, line, 11, y0, 1, 7);
    }
  }

  static void _pipe(Canvas c, Paint p, bool top, bool left) {
    const Color outline = Color(0xFF0B4F12);
    const Color base = Color(0xFF35B43A);
    const Color hi = Color(0xFF8BEA84);
    const Color shade = Color(0xFF1F8A2A);
    if (top) {
      _r(c, p, outline, 0, 0, 16, 16);
      _r(c, p, base, left ? 1 : 0, 1, left ? 15 : 15, 14);
      if (left) {
        _r(c, p, hi, 3, 2, 3, 12);
        _r(c, p, shade, 11, 2, 5, 12);
      } else {
        _r(c, p, hi, 2, 2, 2, 12);
        _r(c, p, shade, 8, 2, 7, 12);
      }
    } else {
      final double x0 = left ? 2 : 0;
      _r(c, p, outline, x0, 0, 14, 16);
      _r(c, p, base, left ? 3 : 0, 0, 13, 16);
      if (left) {
        _r(c, p, hi, 5, 0, 3, 16);
        _r(c, p, shade, 11, 0, 5, 16);
      } else {
        _r(c, p, hi, 1, 0, 2, 16);
        _r(c, p, shade, 7, 0, 6, 16);
      }
    }
  }

  static ui.Picture _build(int t, int theme, int variant) {
    final ThemePal pal = Pals.all[theme];
    final ui.PictureRecorder rec = ui.PictureRecorder();
    final Canvas c = Canvas(rec);
    final Paint p = Paint()..isAntiAlias = false;
    switch (t) {
      case Tl.ground:
      case Tl.dirt:
        if (pal.fillStyle == 0) {
          _r(c, p, pal.fillA, 0, 0, 16, 16);
          _r(c, p, pal.fillB, 8, 0, 8, 8);
          _r(c, p, pal.fillB, 0, 8, 8, 8);
        } else {
          _stoneBricks(c, p, pal.fillA, const Color(0xFF2A2C42), const Color(0xFF5A5E7C));
        }
        if (t == Tl.ground) {
          _r(c, p, pal.topMain, 0, 0, 16, 4);
          _r(c, p, pal.topHi, 0, 0, 16, 1);
          for (int x = 0; x < 16; x += 2) {
            _r(c, p, pal.topDark, x.toDouble(), 4, 2, (x % 4 == 0) ? 3 : 2);
          }
          if (pal.fillStyle == 1) {
            _r(c, p, pal.topDark, 0, 3, 16, 1);
          }
        }
        break;
      case Tl.brick:
        _r(c, p, pal.brick, 0, 0, 16, 16);
        for (int i = 0; i < 4; i++) {
          final double y0 = i * 4.0;
          _r(c, p, pal.brickLine, 0, y0 + 3, 16, 1);
          if (i.isEven) {
            _r(c, p, pal.brickLine, 7, y0, 1, 3);
          } else {
            _r(c, p, pal.brickLine, 3, y0, 1, 3);
            _r(c, p, pal.brickLine, 11, y0, 1, 3);
          }
          _r(c, p, const Color(0x33FFFFFF), 0, y0, 16, 1);
        }
        break;
      case Tl.qblock:
        final Color gold = variant == 0 ? const Color(0xFFF2B01E) : const Color(0xFFFFD84A);
        _r(c, p, const Color(0xFF7A3E08), 0, 0, 16, 16);
        _r(c, p, gold, 1, 1, 14, 14);
        _r(c, p, const Color(0xFFFFE9A0), 1, 1, 14, 1);
        _r(c, p, const Color(0xFFFFE9A0), 1, 1, 1, 14);
        _r(c, p, const Color(0xFFC77A0E), 1, 14, 14, 1);
        _r(c, p, const Color(0xFFC77A0E), 14, 1, 1, 14);
        for (final List<double> pt in <List<double>>[
          <double>[2, 2], <double>[13, 2], <double>[2, 13], <double>[13, 13],
        ]) {
          _r(c, p, const Color(0xFF7A3E08), pt[0], pt[1], 1, 1);
        }
        c.save();
        c.translate(6, 4);
        c.save();
        c.translate(1, 1);
        c.drawPicture(Sprites.I.qGlyphShadow.picture);
        c.restore();
        c.drawPicture(Sprites.I.qGlyph.picture);
        c.restore();
        break;
      case Tl.used:
        _r(c, p, const Color(0xFF4A3322), 0, 0, 16, 16);
        _r(c, p, const Color(0xFF9A7A58), 1, 1, 14, 14);
        _r(c, p, const Color(0xFFB8987A), 1, 1, 14, 1);
        _r(c, p, const Color(0xFF7A5C3E), 1, 14, 14, 1);
        for (final List<double> pt in <List<double>>[
          <double>[2, 2], <double>[13, 2], <double>[2, 13], <double>[13, 13],
        ]) {
          _r(c, p, const Color(0xFF4A3322), pt[0], pt[1], 1, 1);
        }
        break;
      case Tl.pipeTL:
        _pipe(c, p, true, true);
        break;
      case Tl.pipeTR:
        _pipe(c, p, true, false);
        break;
      case Tl.pipeBL:
        _pipe(c, p, false, true);
        break;
      case Tl.pipeBR:
        _pipe(c, p, false, false);
        break;
      case Tl.spike:
        for (int i = 0; i < 2; i++) {
          for (int r = 0; r < 8; r++) {
            final double w = 2.0 * (r ~/ 2 + 1);
            final double x0 = i * 8.0 + (8 - w) / 2;
            final double mid = i * 8.0 + 4;
            _r(c, p, const Color(0xFFE6EAF8), x0, 8.0 + r, mid - x0, 1);
            _r(c, p, const Color(0xFF8A93B0), mid, 8.0 + r, w / 2, 1);
          }
        }
        _r(c, p, const Color(0xFF4A4F68), 0, 15, 16, 1);
        break;
      case Tl.stone:
        _stoneBricks(c, p, const Color(0xFF6A6F8A), const Color(0xFF2A2C42), const Color(0xFF9096B4));
        break;
      case Tl.hard:
        _r(c, p, pal.hardLo, 0, 0, 16, 16);
        _r(c, p, pal.hard, 1, 1, 14, 14);
        _r(c, p, pal.hardHi, 1, 1, 14, 2);
        _r(c, p, pal.hardHi, 1, 1, 2, 14);
        _r(c, p, pal.hardLo, 3, 14, 12, 1);
        _r(c, p, pal.hardLo, 14, 3, 1, 12);
        break;
      case Tl.bridge:
        _r(c, p, const Color(0xFF4A2A10), 0, 9, 16, 3);
        _r(c, p, const Color(0xFFB87A32), 0, 0, 16, 9);
        _r(c, p, const Color(0xFFE0A858), 0, 0, 16, 2);
        _r(c, p, const Color(0xFF6A3E18), 0, 0, 1, 9);
        _r(c, p, const Color(0xFF6A3E18), 8, 0, 1, 9);
        _r(c, p, const Color(0xFF6A3E18), 0, 8, 16, 1);
        break;
      case Tl.gate:
        _r(c, p, const Color(0xFF14142A), 0, 0, 16, 16);
        for (int x = 1; x < 16; x += 4) {
          _r(c, p, const Color(0xFFB8BDD4), x.toDouble(), 0, 2, 16);
          _r(c, p, const Color(0xFF6A6F8A), x + 1.0, 0, 1, 16);
        }
        _r(c, p, const Color(0xFF8A8FA8), 0, 3, 16, 2);
        _r(c, p, const Color(0xFF8A8FA8), 0, 11, 16, 2);
        break;
      default:
        break;
    }
    return rec.endRecording();
  }
}

class GamePainter extends CustomPainter {
  final GameEngine g;
  GamePainter(this.g) : super(repaint: g);

  final Sprites S = Sprites.I;
  final Paint _p = Paint()..isAntiAlias = false;
  static final Map<String, TextPainter> _tp = <String, TextPainter>{};

  ThemePal get pal => Pals.all[g.level.theme];

  void _fill(Canvas c, Color col, double x, double y, double w, double h) {
    _p.color = col;
    c.drawRect(Rect.fromLTWH(x, y, w, h), _p);
  }

  @override
  bool shouldRepaint(covariant GamePainter oldDelegate) => true;

  @override
  void paint(Canvas canvas, Size size) {
    final double scale = size.height / kViewH;
    final double viewW = size.width / scale;
    canvas.save();
    canvas.clipRect(Offset.zero & size);
    canvas.scale(scale, scale);
    final double cam = g.camX.floorToDouble();
    _drawBackground(canvas, viewW, cam);
    double sx = 0, sy = 0;
    if (g.shake > 0) {
      sx = (g.frame % 2 == 0 ? 1 : -1) * math.min(3, g.shake / 4).toDouble();
      sy = (g.frame % 3 == 0 ? 1 : -1) * 1.0;
    }
    canvas.save();
    canvas.translate(-cam + sx, sy);
    _drawBushes(canvas, cam, viewW);
    _drawTiles(canvas, cam, viewW);
    _drawDecor(canvas);
    _drawCoins(canvas, cam, viewW);
    _drawPlatforms(canvas);
    _drawEnemies(canvas, cam, viewW);
    _drawBars(canvas);
    _drawShots(canvas);
    _drawPlayer(canvas);
    _drawParticles(canvas);
    canvas.restore();
    if (g.phase.value == Phase.ending || g.phase.value == Phase.finale) {
      _fill(canvas, const Color(0x22FF5C8A), 0, 0, viewW, kViewH);
    }
    if (g.phase.value != Phase.title) _drawHud(canvas, viewW);
    canvas.restore();
  }

  // ------------------------------------------------------------ background
  void _layer(Canvas c, double cam, double viewW, double factor, double spacing, void Function(double x, int i) draw) {
    final double off = cam * factor;
    final int i0 = (off / spacing).floor() - 1;
    final int i1 = ((off + viewW) / spacing).ceil() + 1;
    for (int i = i0; i <= i1; i++) {
      draw((i * spacing - off).roundToDouble(), i);
    }
  }

  void _blob(Canvas c, double cx, double baseY, double w, double h, Color color, {double step = 2}) {
    _p.color = color;
    final int rows = (h / step).ceil();
    for (int i = 0; i < rows; i++) {
      final double yTop = baseY - h + i * step;
      final double dy = baseY - (yTop + step / 2);
      final double k = 1 - (dy / h) * (dy / h);
      if (k <= 0) continue;
      double hw = (w / 2) * math.sqrt(k);
      hw = (hw / step).round() * step;
      if (hw <= 0) continue;
      c.drawRect(Rect.fromLTWH(cx - hw, yTop, hw * 2, step), _p);
    }
  }

  void _cloud(Canvas c, double x, double y, double s, Color body, Color shade) {
    final List<List<double>> parts = <List<double>>[
      <double>[0, 12, 26, 12],
      <double>[14, 12, 34, 20],
      <double>[32, 12, 26, 14],
    ];
    for (final List<double> pt in parts) {
      _blob(c, x + pt[0] * s, y + 18 * s + 2, pt[2] * s, pt[3] * s, shade);
    }
    for (final List<double> pt in parts) {
      _blob(c, x + pt[0] * s, y + 18 * s, pt[2] * s, pt[3] * s, body);
    }
    _fill(c, body, x - 12 * s, y + 18 * s - 2, 70 * s, 2);
  }

  void _mountain(Canvas c, double cx, double baseY, double w, double h, Color color, Color shade) {
    const double step = 4;
    final int rows = (h / step).ceil();
    for (int i = 0; i < rows; i++) {
      double rw = w * (i + 1) / rows;
      rw = (rw / 8).round() * 8.0;
      if (rw <= 0) rw = 4;
      final double y = baseY - h + i * step;
      _fill(c, color, cx - rw / 2, y, rw / 2, step);
      _fill(c, shade, cx, y, rw / 2, step);
    }
  }

  void _pillHill(Canvas c, double x, double baseY, double w, double h, Color color, Color shade, Color eye) {
    final double r = w / 2;
    final double topY = baseY - h;
    _fill(c, color, x - w / 2, topY + r, w, h - r);
    _blob(c, x, topY + r, w, r, color);
    _fill(c, shade, x + w / 2 - 6, topY + r, 6, h - r);
    final double ey = topY + r + 1;
    _fill(c, eye, x - 7, ey, 2, 6);
    _fill(c, eye, x + 1, ey, 2, 6);
  }

  void _drawBackground(Canvas c, double viewW, double cam) {
    final ThemePal pl = pal;
    final int n = pl.sky.length;
    final double bh = kViewH / n;
    for (int i = 0; i < n; i++) {
      _fill(c, pl.sky[i], 0, (i * bh).floorToDouble(), viewW, bh.ceilToDouble() + 1);
    }
    switch (g.level.theme) {
      case 0:
        _bgMeadow(c, viewW, cam);
        break;
      case 1:
        _bgCanyon(c, viewW, cam);
        break;
      default:
        _bgCastle(c, viewW, cam);
        break;
    }
  }

  void _bgMeadow(Canvas c, double viewW, double cam) {
    final double drift = g.time * 3;
    _layer(c, cam + drift * 3, viewW, 0.12, 190, (double x, int i) {
      final double y = 14 + hash01(i * 7) * 50;
      _cloud(c, x + hash01(i) * 60, y, hash01(i + 40) > 0.5 ? 1.0 : 0.75, const Color(0xFFFFFFFF), const Color(0xFFC6E2FA));
    });
    _layer(c, cam, viewW, 0.22, 230, (double x, int i) {
      _mountain(c, x + 40, 208, 150 + hash01(i) * 50, 80 + hash01(i + 3) * 40, const Color(0xFF6DB87A), const Color(0xFF55A068));
    });
    _layer(c, cam, viewW, 0.45, 150, (double x, int i) {
      final double w = 36 + hash01(i * 3 + 1) * 18;
      final double h = 38 + hash01(i * 5 + 2) * 30;
      _pillHill(c, x + hash01(i + 9) * 40, 208, w, h, const Color(0xFF43B24C), const Color(0xFF2F8F3C), const Color(0xFF14501C));
      if (hash01(i + 77) > 0.4) {
        _pillHill(c, x + 44 + hash01(i + 19) * 30, 208, w * 0.8, h * 0.7, const Color(0xFF4CC055), const Color(0xFF379A44), const Color(0xFF14501C));
      }
    });
  }

  void _bgCanyon(Canvas c, double viewW, double cam) {
    // setting sun
    final double sunX = viewW * 0.72 - cam * 0.02;
    _blob(c, sunX, 150, 70, 70, const Color(0x55FFE080), step: 2);
    _blob(c, sunX, 150, 46, 46, const Color(0xFFFFD36A), step: 2);
    _blob(c, sunX, 150, 34, 34, const Color(0xFFFFF0A0), step: 2);
    _layer(c, cam + g.time * 6, viewW, 0.1, 210, (double x, int i) {
      final double y = 22 + hash01(i * 5) * 60;
      _cloud(c, x + hash01(i) * 40, y, 0.9, const Color(0xFFFFB27A), const Color(0xFFC8607A));
    });
    _layer(c, cam, viewW, 0.2, 260, (double x, int i) {
      final double w = 90 + hash01(i) * 40;
      final double h = 60 + hash01(i + 5) * 40;
      _fill(c, const Color(0xFF7A3A7A), x, 208 - h, w, h);
      _fill(c, const Color(0xFF8A4A8A), x + 6, 208 - h - 12, w - 12, 12);
      _fill(c, const Color(0xFF9A5A9A), x + 14, 208 - h - 22, w - 28, 10);
      _fill(c, const Color(0xFF5A2A62), x + w - 10, 208 - h - 12, 10, h + 12);
    });
    _layer(c, cam, viewW, 0.45, 150, (double x, int i) {
      final double w = 34 + hash01(i * 3 + 1) * 16;
      final double h = 34 + hash01(i * 5 + 2) * 30;
      _pillHill(c, x + hash01(i + 9) * 40, 208, w, h, const Color(0xFFC06A3A), const Color(0xFF9A4A2A), const Color(0xFF4A1A10));
    });
  }

  void _bgCastle(Canvas c, double viewW, double cam) {
    // stars
    for (int i = 0; i < 70; i++) {
      final double sx = ((hash01(i * 3) * 1000) - cam * 0.05) % (viewW + 20);
      final double sy = hash01(i * 3 + 1) * 150;
      final bool tw = ((g.time * 2 + hash01(i) * 10).floor() % 3) == 0;
      _fill(c, tw ? const Color(0xFFFFFFFF) : const Color(0xFF8A90C8), sx, sy, tw ? 2 : 1, tw ? 2 : 1);
    }
    // moon
    final double mx = viewW * 0.8 - cam * 0.02;
    _blob(c, mx, 80, 44, 44, const Color(0xFFEEF0FF), step: 2);
    _blob(c, mx + 8, 76, 34, 34, const Color(0xFF161A4A), step: 2);
    // distant castles
    _layer(c, cam, viewW, 0.18, 240, (double x, int i) {
      final double h = 90 + hash01(i) * 50;
      _fill(c, const Color(0xFF1A1C44), x, 208 - h, 44, h);
      for (int k = 0; k < 4; k++) {
        _fill(c, const Color(0xFF1A1C44), x + k * 12.0, 208 - h - 6, 8, 6);
      }
      _fill(c, const Color(0xFF1A1C44), x + 60, 208 - h * 0.7, 36, h * 0.7);
      for (int k = 0; k < 3; k++) {
        _fill(c, const Color(0xFF1A1C44), x + 60 + k * 14.0, 208 - h * 0.7 - 6, 8, 6);
      }
      _fill(c, const Color(0xFFFFD36A), x + 18, 208 - h + 14, 4, 7);
      _fill(c, const Color(0xFFFFD36A), x + 74, 208 - h * 0.7 + 12, 4, 7);
    });
    // pillars with torches
    _layer(c, cam, viewW, 0.5, 128, (double x, int i) {
      _fill(c, const Color(0xFF22244E), x, 0, 22, 208);
      _fill(c, const Color(0xFF30336A), x, 0, 3, 208);
      _fill(c, const Color(0xFF14163A), x + 19, 0, 3, 208);
      _fill(c, const Color(0xFF30336A), x - 3, 190, 28, 18);
      _fill(c, const Color(0xFF30336A), x - 3, 0, 28, 12);
      final bool fl = ((g.time * 8).floor() + i) % 2 == 0;
      _fill(c, const Color(0xFF4A3A2A), x + 8, 112, 6, 4);
      _fill(c, const Color(0xFFFF8A1F), x + 8, fl ? 102 : 104, 6, fl ? 10 : 8);
      _fill(c, const Color(0xFFFFE066), x + 9, fl ? 105 : 106, 4, 6);
    });
  }

  void _drawBushes(Canvas c, double cam, double viewW) {
    final int th = g.level.theme;
    if (th == 2) return;
    final Color b1 = th == 0 ? const Color(0xFF4CBF3A) : const Color(0xFF9A8A3A);
    final Color b2 = th == 0 ? const Color(0xFF2F9A2A) : const Color(0xFF6A5A22);
    final int i0 = (cam / 110).floor() - 1;
    final int i1 = ((cam + viewW) / 110).ceil() + 1;
    for (int i = i0; i <= i1; i++) {
      final double x = i * 110 + hash01(i * 11) * 60;
      final double w = 28 + hash01(i * 13) * 20;
      _blob(c, x, 208, w, 14, b2, step: 2);
      _blob(c, x - 2, 208, w - 2, 12, b1, step: 2);
      _blob(c, x + w * 0.35, 208, w * 0.6, 18, b1, step: 2);
    }
  }

  // ----------------------------------------------------------------- tiles
  void _drawTiles(Canvas c, double cam, double viewW) {
    final Level lv = g.level;
    final int c0 = math.max(0, (cam / kTile).floor());
    final int c1 = math.min(lv.cols - 1, ((cam + viewW) / kTile).floor());
    final Map<int, double> bumpOff = <int, double>{};
    for (final Bump b in g.bumps) {
      bumpOff[b.r * 10000 + b.c] = math.sin(b.t / 10.0 * math.pi) * 5.0;
    }
    final int qv = ((g.time * 4).floor() % 6 == 0) ? 1 : 0;
    for (int r = 0; r < kRows; r++) {
      final List<int> row = lv.tiles[r];
      for (int col = c0; col <= c1; col++) {
        final int t = row[col];
        if (t == 0) continue;
        final double x = col * kTile;
        double y = r * kTile;
        if (t == Tl.lava || t == Tl.lavaDeep) {
          _drawLava(c, x, y, t == Tl.lava && (r == 0 || !Tl.isLava(lv.tiles[r - 1][col])));
          continue;
        }
        if (bumpOff.isNotEmpty) {
          final double? o = bumpOff[r * 10000 + col];
          if (o != null) y -= o;
        }
        c.save();
        c.translate(x, y);
        c.drawPicture(TileArt.get(t, lv.theme, t == Tl.qblock ? qv : 0));
        c.restore();
      }
    }
  }

  void _drawLava(Canvas c, double x, double y, bool surface) {
    _fill(c, const Color(0xFFE8431A), x, y, 16, 16);
    final double t = g.time;
    for (int k = 0; k < 3; k++) {
      final double bx = x + ((hash01((x ~/ 16) * 3 + k) * 12) + (t * 4 * (k + 1))) % 14;
      final double by = y + 6 + k * 4 + math.sin(t * 2 + k + x) * 1.5;
      _fill(c, const Color(0xFFFF7A1F), bx, by, 3, 2);
    }
    if (surface) {
      _fill(c, const Color(0xFFFF9A1F), x, y + 4, 16, 2);
      for (int i = 0; i < 8; i++) {
        final double px = x + i * 2.0;
        final double hh = 2 + ((math.sin(t * 3 + px * 0.45) + 1) * 1.5).floorToDouble();
        _fill(c, const Color(0xFFFF9A1F), px, y + 4 - hh, 2, hh);
        _fill(c, const Color(0xFFFFE066), px, y + 4 - hh, 2, 1);
      }
    }
  }

  // ----------------------------------------------------------------- decor
  void _drawDecor(Canvas c) {
    final Level lv = g.level;
    // checkpoint
    if (lv.cpX >= 0) {
      final double x = lv.cpX;
      _fill(c, const Color(0xFFDDE2F0), x + 7, 172, 2, 36);
      _fill(c, const Color(0xFFFFD23F), x + 6, 169, 4, 4);
      final bool on = g.cpActive;
      final double wave = on ? math.sin(g.time * 6) * 1.0 : 0;
      _fill(c, on ? const Color(0xFFFF4D6D) : const Color(0xFF8A90A8), x + 9, 175 + wave, 11, 8);
      S.heart.draw(c, x + 10, 175.5 + wave, scale: 1.0);
    }
    // flag + castle
    if (lv.flagX >= 0) {
      final double fx = lv.flagX;
      _fill(c, const Color(0xFFE8ECF4), fx + 7, 48, 2, 160);
      _fill(c, const Color(0xFFA8B0C8), fx + 8, 48, 1, 160);
      _fill(c, const Color(0xFFFFD23F), fx + 5, 43, 6, 6);
      _fill(c, const Color(0xFFFFF0A0), fx + 6, 44, 2, 2);
      final double fy = 54 + g.flagDrop * 126;
      const List<double> widths = <double>[16, 16, 14, 14, 12, 12, 10, 10, 8, 6, 4, 2];
      for (int i = 0; i < widths.length; i++) {
        _fill(c, const Color(0xFFFFFFFF), fx + 7 - widths[i], fy + i, widths[i], 1);
      }
      S.heart.draw(c, fx - 6, fy + 1, scale: 0.9);
      _drawCastle(c, lv.flagX + 4 * kTile);
    }
    // princess
    if (lv.princessX >= 0) {
      final double px = lv.princessX;
      final bool arrived = g.arriveT >= 0;
      // glow
      if (arrived) {
        _blob(c, px + 8, kGroundY, 60 + math.sin(g.time * 3) * 4, 44, const Color(0x33FFD6E8), step: 2);
      }
      final int f = ((g.time * 2.5).floor()) % 2;
      (f == 0 ? S.princessA : S.princessB).draw(c, px, kGroundY - 24, flip: true);
      if (g.arriveT >= 20) {
        final double ax = g.player.cx;
        final double mx = (ax + px + 8) / 2;
        final double pulse = 3.0 + math.sin(g.time * 6) * 0.35;
        S.heart.draw(c, mx - 4.5 * pulse, kGroundY - 62 - math.sin(g.time * 3) * 3, scale: pulse);
      }
    }
  }

  void _drawCastle(Canvas c, double x) {
    final bool dark = g.level.theme == 2;
    final Color wall = dark ? const Color(0xFF6A6F8A) : const Color(0xFFB5603A);
    final Color line = dark ? const Color(0xFF2A2C42) : const Color(0xFF5A2A14);
    final Color hi = dark ? const Color(0xFF9096B4) : const Color(0xFFD98050);
    // body
    _fill(c, wall, x + 16, 160, 48, 48);
    _fill(c, wall, x, 144, 20, 64);
    _fill(c, wall, x + 60, 144, 20, 64);
    for (int i = 0; i < 13; i++) {
      _fill(c, line, x + 16, 160 + i * 4.0 + 3, 48, 1);
    }
    for (int i = 0; i < 16; i++) {
      _fill(c, line, x, 144 + i * 4.0 + 3, 20, 1);
      _fill(c, line, x + 60, 144 + i * 4.0 + 3, 20, 1);
    }
    // battlements
    for (int k = 0; k < 3; k++) {
      _fill(c, wall, x + k * 8.0, 136, 6, 8);
      _fill(c, wall, x + 60 + k * 8.0, 136, 6, 8);
    }
    for (int k = 0; k < 4; k++) {
      _fill(c, wall, x + 18 + k * 12.0, 152, 8, 8);
    }
    _fill(c, hi, x + 16, 160, 48, 1);
    // door
    _fill(c, const Color(0xFF14101A), x + 32, 184, 16, 24);
    _blob(c, x + 40, 184, 16, 8, const Color(0xFF14101A), step: 2);
    // windows
    _fill(c, const Color(0xFFFFD36A), x + 7, 156, 5, 8);
    _fill(c, const Color(0xFFFFD36A), x + 67, 156, 5, 8);
    // little heart banner
    _fill(c, const Color(0xFFDDE2F0), x + 39, 122, 2, 14);
    S.heart.draw(c, x + 41, 122, scale: 0.9);
  }

  // ---------------------------------------------------------------- coins
  void _coinAt(Canvas c, double x, double y, int f) {
    const List<double> ws = <double>[8, 6, 2, 6];
    final double w = ws[f % 4];
    final double bx = (x - w / 2).floorToDouble();
    final double by = (y - 7).floorToDouble();
    _fill(c, const Color(0xFFB36B00), bx - 1, by, w + 2, 14);
    _fill(c, const Color(0xFFFFD23F), bx, by + 1, w, 12);
    if (w > 2) {
      _fill(c, const Color(0xFFFFF3A0), bx + 1, by + 2, 1, 7);
    }
    if (w >= 8) {
      _fill(c, const Color(0xFFD99A10), bx + 3, by + 4, 2, 6);
    }
  }

  void _drawCoins(Canvas c, double cam, double viewW) {
    for (final Coin k in g.coinList) {
      if (k.x < cam - 16 || k.x > cam + viewW + 16) continue;
      _coinAt(c, k.x, k.y, ((g.time * 8) + k.x * 0.05).floor());
    }
    for (final PopCoin pc in g.popCoins) {
      _coinAt(c, pc.x, pc.y, (g.time * 14).floor());
    }
    for (final Pickup k in g.pickups) {
      final double bob = k.t > 16 ? math.sin(g.time * 5) * 1.5 : 0;
      if (k.t <= 16) {
        // emerging: clip so the heart appears to rise out of the block
        c.save();
        c.clipRect(Rect.fromLTRB(k.x - 12, 0, k.x + 12, k.startY - 8));
        S.heart.draw(c, k.x - 4.5, k.y - 4, scale: 1.0);
        c.restore();
      } else {
        S.heart.draw(c, k.x - 4.5, k.y - 4 + bob, scale: 1.0);
      }
    }
  }

  // ------------------------------------------------------------- platforms
  void _drawPlatforms(Canvas c) {
    for (final MovingPlatform mp in g.platforms) {
      final double x = mp.x.roundToDouble();
      final double y = mp.y.roundToDouble();
      _fill(c, pal.platDark, x, y, mp.w, 8);
      _fill(c, pal.plat, x + 1, y + 1, mp.w - 2, 5);
      _fill(c, const Color(0x55FFFFFF), x + 1, y + 1, mp.w - 2, 1);
      for (double sx = x + 8; sx < x + mp.w - 4; sx += 16) {
        _fill(c, pal.platDark, sx, y + 1, 1, 5);
      }
      _fill(c, pal.platDark, x + 1, y + 6, mp.w - 2, 1);
    }
  }

  // ---------------------------------------------------------------- enemies
  void _fireball(Canvas c, double x, double y, double r) {
    final bool fl = (g.frame ~/ 3) % 2 == 0;
    final double rr = fl ? r : r - 1;
    _fill(c, const Color(0xFFE02A10), x - rr, y - rr + 1, rr * 2, rr * 2 - 2);
    _fill(c, const Color(0xFFE02A10), x - rr + 1, y - rr, rr * 2 - 2, rr * 2);
    _fill(c, const Color(0xFFFF8A1F), x - rr + 1, y - rr + 2, rr * 2 - 2, rr * 2 - 4);
    _fill(c, const Color(0xFFFFE066), x - rr + 2, y - rr + 3, math.max(2, rr * 2 - 4), math.max(2, rr * 2 - 6));
  }

  void _drawEnemies(Canvas c, double cam, double viewW) {
    for (final Enemy e in g.enemies) {
      if (e.x < cam - 60 || e.x > cam + viewW + 60) continue;
      final int f = (e.anim * 6).floor() % 2;
      final bool flip = e.dir < 0 ? false : true; // sprites face right by default; critters are symmetric
      switch (e.type) {
        case EType.critter:
          if (e.squish > 0) {
            S.critterFlat.draw(c, (e.x - 1).roundToDouble(), (e.bottom - 16).roundToDouble());
          } else {
            (f == 0 ? S.critterA : S.critterB).draw(c, (e.x - 1).roundToDouble(), (e.bottom - 16).roundToDouble(), flipY: e.knocked);
          }
          break;
        case EType.turtle:
          (f == 0 ? S.turtleA : S.turtleB).draw(c, (e.x - 2).roundToDouble(), (e.bottom - 16).roundToDouble(), flip: !flip, flipY: e.knocked);
          break;
        case EType.shell:
          S.shell.draw(c, (e.x - 2).roundToDouble(), (e.bottom - 16).roundToDouble(), flipY: e.knocked);
          break;
        case EType.spiny:
          (f == 0 ? S.spinyA : S.spinyB).draw(c, (e.x - 1).roundToDouble(), (e.bottom - 16).roundToDouble(), flip: !flip, flipY: e.knocked);
          break;
        case EType.jumper:
          final double cy = e.cy;
          if (e.vy.abs() > 0.2) {
            final double dir = e.vy > 0 ? -1 : 1;
            _fill(c, const Color(0xFFE02A10), e.cx - 2, cy + dir * 8, 4, 5);
          }
          _fireball(c, e.cx, cy, 6);
          break;
        case EType.boss:
          if (e.invuln > 0 && (g.frame ~/ 4) % 2 == 0 && !e.knocked) break;
          S.boss.draw(c, (e.cx - 16).roundToDouble(), (e.bottom - 32).roundToDouble(), flip: e.dir < 0, scale: 2.0, flipY: e.knocked);
          if (!e.knocked) {
            for (int i = 0; i < 3; i++) {
              S.heart.draw(c, e.cx - 15 + i * 10.0, e.y - 12, scale: 0.9);
              if (i >= e.hp) {
                _fill(c, const Color(0xAA000000), e.cx - 15 + i * 10.0, e.y - 12, 8, 7);
              }
            }
          }
          break;
      }
    }
  }

  void _drawBars(Canvas c) {
    for (final FireBar fb in g.bars) {
      if (fb.px < g.camX - 100 || fb.px > g.camX + g.viewW + 100) continue;
      for (int i = 0; i < fb.balls; i++) {
        final Offset b = fb.ball(i);
        _fireball(c, b.dx.roundToDouble(), b.dy.roundToDouble(), 4);
      }
    }
  }

  void _drawShots(Canvas c) {
    for (final FireShot s in g.shots) {
      _fireball(c, s.x, s.y, 5);
      _fill(c, const Color(0xAAFF8A1F), s.x - s.vx.sign * 9, s.y - 2, 5, 4);
    }
  }

  // ----------------------------------------------------------------- player
  void _drawPlayer(Canvas c) {
    final Player p = g.player;
    if (p.hidden) return;
    if (p.invuln > 0 && (g.frame ~/ 3) % 2 == 0 && !p.dead) return;
    PixelSprite spr;
    if (p.dead || p.cheering) {
      spr = S.alexCheer;
    } else if (g.phase.value == Phase.clearing && g.clearStage == 0) {
      spr = S.alexJump;
    } else if (!p.onGround) {
      spr = S.alexJump;
    } else if (p.vx.abs() > 0.15) {
      spr = S.alexRun[p.anim.floor() % 4];
    } else {
      spr = S.alexIdle;
    }
    spr.draw(c, (p.x - 3).roundToDouble(), (p.y - 2).roundToDouble(), flip: !p.facingRight);
  }

  void _drawParticles(Canvas c) {
    for (final Particle q in g.particles) {
      if (q.heart) {
        final double a = clampD(q.life / q.maxLife * 2.0, 0, 1);
        if (a < 0.5 && (g.frame ~/ 3) % 2 == 0) continue;
        S.heart.draw(c, q.x - 4.5 * q.size * 0.5, q.y - 4 * q.size * 0.5, scale: q.size * 0.5 + 0.5);
      } else {
        final int alpha = (255 * clampD(q.life / q.maxLife * 1.6, 0, 1)).round();
        _fill(c, q.color.withAlpha(alpha), q.x.roundToDouble(), q.y.roundToDouble(), q.size, q.size);
      }
    }
  }

  // -------------------------------------------------------------------- HUD
  TextPainter _tpFor(String s, double size, Color color, bool shadow) {
    final String key = '$s|$size|${color.hashCode}|$shadow';
    TextPainter? t = _tp[key];
    if (t == null) {
      if (_tp.length > 200) _tp.clear();
      t = TextPainter(
        text: TextSpan(
          text: s,
          style: TextStyle(
            fontSize: size,
            color: color,
            fontWeight: FontWeight.w900,
            fontFamily: 'monospace',
            letterSpacing: 0.5,
            height: 1.0,
            shadows: shadow ? const <Shadow>[Shadow(color: Color(0xFF000000), offset: Offset(1, 1))] : null,
          ),
        ),
        textDirection: TextDirection.ltr,
      )..layout();
      _tp[key] = t;
    }
    return t;
  }

  void _text(Canvas c, String s, double x, double y, {double size = 9, Color color = const Color(0xFFFFFFFF), int align = 0}) {
    final TextPainter t = _tpFor(s, size, color, true);
    double dx = x;
    if (align == 1) dx = x - t.width / 2;
    if (align == 2) dx = x - t.width;
    t.paint(c, Offset(dx.roundToDouble(), y.roundToDouble()));
  }

  void _drawHud(Canvas c, double viewW) {
    _fill(c, const Color(0x33000000), 0, 0, viewW, 26);
    _text(c, 'ALEX x${g.lives}', 8, 4, color: const Color(0xFFFFE680));
    for (int i = 0; i < g.player.hp; i++) {
      S.heart.draw(c, 8 + i * 11.0, 14.5, scale: 1.0);
    }
    final double cx = viewW * 0.30;
    _coinAt(c, cx, 10, (g.time * 6).floor());
    _text(c, 'x${g.coins.toString().padLeft(2, '0')}', cx + 8, 4);
    _text(c, 'WORLD', viewW * 0.50, 4, align: 1, color: const Color(0xFFFFE680));
    _text(c, worldLabel(g.levelIndex), viewW * 0.50, 14, align: 1);
    _text(c, 'SCORE', viewW - 40, 4, align: 2, color: const Color(0xFFFFE680));
    _text(c, g.score.toString().padLeft(6, '0'), viewW - 40, 14, align: 2);
  }
}

// ---------------------------------------------------------------------------
// 7. UI  -  screen, controls, overlays
// ---------------------------------------------------------------------------

const Color kGold = Color(0xFFFFD23F);
const Color kRed = Color(0xFFE52521);
const Color kPink = Color(0xFFFF6B8A);
const Color kNavy = Color(0xFF0E1033);

class GameScreen extends StatefulWidget {
  const GameScreen({super.key});

  @override
  State<GameScreen> createState() => _GameScreenState();
}

class _GameScreenState extends State<GameScreen> with SingleTickerProviderStateMixin, WidgetsBindingObserver {
  late final ArcadeAudio audio;
  late final GameEngine engine;
  late final GamePainter painter;
  late final Ticker _ticker;
  final FocusNode _focus = FocusNode();
  Duration _last = Duration.zero;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
    audio = ArcadeAudio();
    engine = GameEngine(audio);
    painter = GamePainter(engine);
    audio.init().then((_) {
      audio.warmUp();
      if (mounted && engine.phase.value == Phase.title) {
        audio.playMusic('music1', volume: 0.3);
      }
    });
    _ticker = createTicker(_onTick)..start();
  }

  void _onTick(Duration elapsed) {
    final double dt = (elapsed - _last).inMicroseconds / 1000000.0;
    _last = elapsed;
    engine.tick(dt);
  }

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    if (state != AppLifecycleState.resumed) {
      if (engine.phase.value == Phase.playing && !engine.paused.value) {
        engine.togglePause();
      }
      audio.pauseMusic();
    }
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    _ticker.dispose();
    _focus.dispose();
    super.dispose();
  }

  KeyEventResult _onKey(FocusNode node, KeyEvent e) {
    final bool pressed = e is! KeyUpEvent;
    final LogicalKeyboardKey k = e.logicalKey;
    if (k == LogicalKeyboardKey.arrowLeft || k == LogicalKeyboardKey.keyA) {
      engine.inLeft = pressed;
      return KeyEventResult.handled;
    }
    if (k == LogicalKeyboardKey.arrowRight || k == LogicalKeyboardKey.keyD) {
      engine.inRight = pressed;
      return KeyEventResult.handled;
    }
    if (k == LogicalKeyboardKey.space ||
        k == LogicalKeyboardKey.arrowUp ||
        k == LogicalKeyboardKey.keyW ||
        k == LogicalKeyboardKey.keyZ ||
        k == LogicalKeyboardKey.keyK) {
      engine.inJump = pressed;
      return KeyEventResult.handled;
    }
    if (k == LogicalKeyboardKey.shiftLeft ||
        k == LogicalKeyboardKey.shiftRight ||
        k == LogicalKeyboardKey.keyX ||
        k == LogicalKeyboardKey.keyJ) {
      engine.inRun = pressed;
      return KeyEventResult.handled;
    }
    if (e is KeyDownEvent) {
      if (k == LogicalKeyboardKey.enter && engine.phase.value == Phase.title) {
        engine.startGame();
        return KeyEventResult.handled;
      }
      if (k == LogicalKeyboardKey.escape || k == LogicalKeyboardKey.keyP) {
        engine.togglePause();
        return KeyEventResult.handled;
      }
    }
    return KeyEventResult.ignored;
  }

  Widget _overlayFor(Phase ph) {
    switch (ph) {
      case Phase.title:
        return TitleOverlay(engine: engine);
      case Phase.intro:
        return IntroOverlay(engine: engine);
      case Phase.playing:
        return ValueListenableBuilder<bool>(
          valueListenable: engine.paused,
          builder: (BuildContext context, bool paused, Widget? child) {
            if (paused) return PauseOverlay(engine: engine);
            return Stack(
              fit: StackFit.expand,
              children: <Widget>[
                ControlsOverlay(engine: engine),
                Positioned(
                  top: 6,
                  right: 8 + MediaQuery.of(context).padding.right,
                  child: SmallRoundButton(
                    onTap: engine.togglePause,
                    child: const CustomPaint(size: Size(16, 16), painter: _PauseIconPainter()),
                  ),
                ),
              ],
            );
          },
        );
      case Phase.levelClear:
        return LevelClearOverlay(engine: engine);
      case Phase.gameOver:
        return GameOverOverlay(engine: engine);
      case Phase.finale:
        return FinaleOverlay(engine: engine);
      case Phase.dying:
      case Phase.clearing:
      case Phase.ending:
        return const SizedBox.shrink();
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.black,
      body: Focus(
        focusNode: _focus,
        autofocus: true,
        onKeyEvent: _onKey,
        child: LayoutBuilder(
          builder: (BuildContext context, BoxConstraints cons) {
            final double scale = cons.maxHeight / kViewH;
            engine.viewW = cons.maxWidth / scale;
            return Stack(
              fit: StackFit.expand,
              children: <Widget>[
                RepaintBoundary(
                  child: CustomPaint(painter: painter, size: Size.infinite),
                ),
                ValueListenableBuilder<Phase>(
                  valueListenable: engine.phase,
                  builder: (BuildContext context, Phase ph, Widget? child) => _overlayFor(ph),
                ),
              ],
            );
          },
        ),
      ),
    );
  }
}

// ---------------------------------------------------------------------------
// Small shared widgets
// ---------------------------------------------------------------------------

TextStyle pixelStyle(double size, Color color, {double spacing = 1.0}) => TextStyle(
      fontSize: size,
      color: color,
      fontWeight: FontWeight.w900,
      fontFamily: 'monospace',
      letterSpacing: spacing,
      height: 1.1,
      shadows: const <Shadow>[Shadow(color: Color(0xFF000000), offset: Offset(2, 2))],
    );

class OutlinedText extends StatelessWidget {
  final String text;
  final double size;
  final Color fill;
  final Color stroke;
  final double strokeWidth;
  final TextAlign align;
  const OutlinedText(
    this.text, {
    super.key,
    required this.size,
    this.fill = kGold,
    this.stroke = const Color(0xFF3A0A0A),
    this.strokeWidth = 6,
    this.align = TextAlign.center,
  });

  @override
  Widget build(BuildContext context) {
    final TextStyle base = TextStyle(
      fontSize: size,
      fontWeight: FontWeight.w900,
      fontFamily: 'monospace',
      letterSpacing: size * 0.06,
      height: 1.05,
    );
    return Stack(
      alignment: Alignment.center,
      children: <Widget>[
        Text(
          text,
          textAlign: align,
          style: base.copyWith(
            foreground: Paint()
              ..style = PaintingStyle.stroke
              ..strokeWidth = strokeWidth
              ..strokeJoin = StrokeJoin.round
              ..color = stroke,
          ),
        ),
        Text(text, textAlign: align, style: base.copyWith(color: fill)),
      ],
    );
  }
}

class PixelPanel extends StatelessWidget {
  final Widget child;
  final Color border;
  final EdgeInsets padding;
  const PixelPanel({super.key, required this.child, this.border = kGold, this.padding = const EdgeInsets.all(18)});

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: padding,
      decoration: BoxDecoration(
        color: const Color(0xEE0E1033),
        border: Border.all(color: border, width: 4),
        boxShadow: const <BoxShadow>[BoxShadow(color: Color(0xCC000000), offset: Offset(6, 6))],
      ),
      child: child,
    );
  }
}

class PixelButton extends StatefulWidget {
  final String label;
  final VoidCallback onTap;
  final Color color;
  final double fontSize;
  const PixelButton({
    super.key,
    required this.label,
    required this.onTap,
    this.color = kRed,
    this.fontSize = 20,
  });

  @override
  State<PixelButton> createState() => _PixelButtonState();
}

class _PixelButtonState extends State<PixelButton> {
  bool _down = false;

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      behavior: HitTestBehavior.opaque,
      onTapDown: (_) => setState(() => _down = true),
      onTapCancel: () => setState(() => _down = false),
      onTapUp: (_) => setState(() => _down = false),
      onTap: widget.onTap,
      child: Transform.translate(
        offset: _down ? const Offset(0, 4) : Offset.zero,
        child: Container(
          padding: EdgeInsets.symmetric(horizontal: widget.fontSize * 1.2, vertical: widget.fontSize * 0.55),
          decoration: BoxDecoration(
            color: widget.color,
            border: Border.all(color: const Color(0xFFFFFFFF), width: 3),
            boxShadow: _down
                ? const <BoxShadow>[]
                : const <BoxShadow>[BoxShadow(color: Color(0xFF000000), offset: Offset(0, 5))],
          ),
          child: Text(widget.label, style: pixelStyle(widget.fontSize, Colors.white, spacing: 2)),
        ),
      ),
    );
  }
}

class SmallRoundButton extends StatelessWidget {
  final Widget child;
  final VoidCallback onTap;
  const SmallRoundButton({super.key, required this.child, required this.onTap});

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      behavior: HitTestBehavior.opaque,
      onTap: onTap,
      child: Container(
        width: 40,
        height: 40,
        alignment: Alignment.center,
        decoration: BoxDecoration(
          color: const Color(0x99000000),
          shape: BoxShape.circle,
          border: Border.all(color: const Color(0xCCFFFFFF), width: 2),
        ),
        child: child,
      ),
    );
  }
}

class _PauseIconPainter extends CustomPainter {
  const _PauseIconPainter();
  @override
  void paint(Canvas canvas, Size size) {
    final Paint p = Paint()..color = Colors.white;
    canvas.drawRect(Rect.fromLTWH(2, 1, 4, 14), p);
    canvas.drawRect(Rect.fromLTWH(10, 1, 4, 14), p);
  }

  @override
  bool shouldRepaint(covariant CustomPainter oldDelegate) => false;
}

class _ArrowPainter extends CustomPainter {
  final bool right;
  final Color color;
  const _ArrowPainter(this.right, this.color);
  @override
  void paint(Canvas canvas, Size size) {
    final Paint p = Paint()..color = color;
    final Path path = Path();
    if (right) {
      path.moveTo(size.width * 0.25, size.height * 0.1);
      path.lineTo(size.width * 0.85, size.height * 0.5);
      path.lineTo(size.width * 0.25, size.height * 0.9);
    } else {
      path.moveTo(size.width * 0.75, size.height * 0.1);
      path.lineTo(size.width * 0.15, size.height * 0.5);
      path.lineTo(size.width * 0.75, size.height * 0.9);
    }
    path.close();
    canvas.drawPath(path, p);
  }

  @override
  bool shouldRepaint(covariant _ArrowPainter old) => old.color != color || old.right != right;
}

class _SpritePainter extends CustomPainter {
  final PixelSprite sprite;
  final double scale;
  final bool flip;
  const _SpritePainter(this.sprite, this.scale, this.flip);
  @override
  void paint(Canvas canvas, Size size) {
    sprite.draw(canvas, 0, 0, scale: scale, flip: flip);
  }

  @override
  bool shouldRepaint(covariant _SpritePainter old) => old.sprite != sprite || old.scale != scale;
}

class SpriteBox extends StatelessWidget {
  final PixelSprite sprite;
  final double scale;
  final bool flip;
  const SpriteBox(this.sprite, {super.key, this.scale = 3, this.flip = false});

  @override
  Widget build(BuildContext context) {
    return SizedBox(
      width: sprite.w * scale,
      height: sprite.h * scale,
      child: CustomPaint(painter: _SpritePainter(sprite, scale, flip)),
    );
  }
}

// ---------------------------------------------------------------------------
// Controls
// ---------------------------------------------------------------------------

class ControlsOverlay extends StatelessWidget {
  final GameEngine engine;
  const ControlsOverlay({super.key, required this.engine});

  @override
  Widget build(BuildContext context) {
    final EdgeInsets pad = MediaQuery.of(context).padding;
    return Stack(
      fit: StackFit.expand,
      children: <Widget>[
        Positioned(
          left: 18 + pad.left,
          bottom: 16,
          child: DPad(engine: engine),
        ),
        Positioned(
          right: 18 + pad.right,
          bottom: 14,
          child: Row(
            crossAxisAlignment: CrossAxisAlignment.end,
            children: <Widget>[
              Padding(
                padding: const EdgeInsets.only(bottom: 34),
                child: HoldButton(
                  size: 72,
                  label: 'DASH',
                  color: const Color(0xFF2F7FE0),
                  onChanged: (bool v) => engine.inRun = v,
                ),
              ),
              const SizedBox(width: 14),
              HoldButton(
                size: 94,
                label: 'JUMP',
                color: kRed,
                onChanged: (bool v) => engine.inJump = v,
              ),
            ],
          ),
        ),
      ],
    );
  }
}

class DPad extends StatefulWidget {
  final GameEngine engine;
  const DPad({super.key, required this.engine});

  @override
  State<DPad> createState() => _DPadState();
}

class _DPadState extends State<DPad> {
  static const double w = 184;
  static const double h = 88;
  int _dir = 0;
  int? _pointer;

  void _set(int d) {
    if (d == _dir) return;
    setState(() => _dir = d);
    widget.engine.inLeft = d < 0;
    widget.engine.inRight = d > 0;
  }

  int _calc(Offset local) => local.dx < w * 0.5 ? -1 : 1;

  @override
  void dispose() {
    widget.engine.inLeft = false;
    widget.engine.inRight = false;
    super.dispose();
  }

  Widget _btn(bool right) {
    final bool active = right ? _dir > 0 : _dir < 0;
    return Container(
      width: w / 2 - 4,
      height: h,
      alignment: Alignment.center,
      decoration: BoxDecoration(
        color: active ? const Color(0xAAFFFFFF) : const Color(0x66000000),
        borderRadius: BorderRadius.circular(18),
        border: Border.all(color: const Color(0xCCFFFFFF), width: 3),
      ),
      child: CustomPaint(
        size: const Size(40, 44),
        painter: _ArrowPainter(right, active ? const Color(0xFF222222) : const Color(0xDDFFFFFF)),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Listener(
      behavior: HitTestBehavior.opaque,
      onPointerDown: (PointerDownEvent e) {
        _pointer = e.pointer;
        _set(_calc(e.localPosition));
      },
      onPointerMove: (PointerMoveEvent e) {
        if (e.pointer == _pointer) _set(_calc(e.localPosition));
      },
      onPointerUp: (PointerUpEvent e) {
        if (e.pointer == _pointer) {
          _pointer = null;
          _set(0);
        }
      },
      onPointerCancel: (PointerCancelEvent e) {
        if (e.pointer == _pointer) {
          _pointer = null;
          _set(0);
        }
      },
      child: SizedBox(
        width: w,
        height: h,
        child: Row(
          mainAxisAlignment: MainAxisAlignment.spaceBetween,
          children: <Widget>[_btn(false), _btn(true)],
        ),
      ),
    );
  }
}

class HoldButton extends StatefulWidget {
  final double size;
  final String label;
  final Color color;
  final ValueChanged<bool> onChanged;
  const HoldButton({
    super.key,
    required this.size,
    required this.label,
    required this.color,
    required this.onChanged,
  });

  @override
  State<HoldButton> createState() => _HoldButtonState();
}

class _HoldButtonState extends State<HoldButton> {
  bool _down = false;
  int? _pointer;

  void _set(bool v) {
    if (_down == v) return;
    setState(() => _down = v);
    widget.onChanged(v);
  }

  @override
  void dispose() {
    if (_down) widget.onChanged(false);
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Listener(
      behavior: HitTestBehavior.opaque,
      onPointerDown: (PointerDownEvent e) {
        _pointer = e.pointer;
        _set(true);
      },
      onPointerUp: (PointerUpEvent e) {
        if (e.pointer == _pointer) _set(false);
      },
      onPointerCancel: (PointerCancelEvent e) {
        if (e.pointer == _pointer) _set(false);
      },
      child: Container(
        width: widget.size,
        height: widget.size,
        alignment: Alignment.center,
        decoration: BoxDecoration(
          shape: BoxShape.circle,
          color: _down ? widget.color : widget.color.withAlpha(150),
          border: Border.all(color: _down ? Colors.white : const Color(0xCCFFFFFF), width: _down ? 5 : 3),
          boxShadow: _down
              ? const <BoxShadow>[]
              : const <BoxShadow>[BoxShadow(color: Color(0x88000000), offset: Offset(0, 4))],
        ),
        child: Text(widget.label, style: pixelStyle(widget.size * 0.21, Colors.white, spacing: 1)),
      ),
    );
  }
}

// ---------------------------------------------------------------------------
// Overlays
// ---------------------------------------------------------------------------

class TitleOverlay extends StatefulWidget {
  final GameEngine engine;
  const TitleOverlay({super.key, required this.engine});

  @override
  State<TitleOverlay> createState() => _TitleOverlayState();
}

class _TitleOverlayState extends State<TitleOverlay> with SingleTickerProviderStateMixin {
  late final AnimationController _pulse;

  @override
  void initState() {
    super.initState();
    _pulse = AnimationController(vsync: this, duration: const Duration(milliseconds: 900))..repeat(reverse: true);
  }

  @override
  void dispose() {
    _pulse.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final Sprites s = Sprites.I;
    return Stack(
      fit: StackFit.expand,
      children: <Widget>[
        const DecoratedBox(
          decoration: BoxDecoration(
            gradient: LinearGradient(
              begin: Alignment.topCenter,
              end: Alignment.bottomCenter,
              colors: <Color>[Color(0x88000020), Color(0x11000000), Color(0xAA000010)],
            ),
          ),
        ),
        Center(
          child: Padding(
            padding: const EdgeInsets.all(8),
            child: FittedBox(
              fit: BoxFit.scaleDown,
              child: Column(
                mainAxisSize: MainAxisSize.min,
                children: <Widget>[
                  const OutlinedText('SUPER ALEX', size: 66, fill: kGold, stroke: Color(0xFF8A1010), strokeWidth: 10),
                  const SizedBox(height: 4),
                  Text('A 2-YEAR ANNIVERSARY ADVENTURE  ❤', style: pixelStyle(16, kPink, spacing: 2)),
                  const SizedBox(height: 16),
                  Row(
                    mainAxisSize: MainAxisSize.min,
                    crossAxisAlignment: CrossAxisAlignment.end,
                    children: <Widget>[
                      SpriteBox(s.alexIdle, scale: 4),
                      const SizedBox(width: 26),
                      AnimatedBuilder(
                        animation: _pulse,
                        builder: (BuildContext context, Widget? child) {
                          return Transform.scale(scale: 1.0 + _pulse.value * 0.07, child: child);
                        },
                        child: PixelButton(
                          label: '▶ PRESS START',
                          fontSize: 22,
                          onTap: widget.engine.startGame,
                        ),
                      ),
                      const SizedBox(width: 26),
                      SpriteBox(s.princessA, scale: 4),
                    ],
                  ),
                  const SizedBox(height: 14),
                  Text(
                    '10 LEVELS  •  3 WORLDS  •  ONE PRINCESS',
                    style: pixelStyle(13, Colors.white, spacing: 2),
                  ),
                ],
              ),
            ),
          ),
        ),
        Positioned(
          top: 8,
          right: 12 + MediaQuery.of(context).padding.right,
          child: _MuteButton(audio: widget.engine.audio),
        ),
      ],
    );
  }
}

class _MuteButton extends StatefulWidget {
  final ArcadeAudio audio;
  const _MuteButton({required this.audio});

  @override
  State<_MuteButton> createState() => _MuteButtonState();
}

class _MuteButtonState extends State<_MuteButton> {
  @override
  Widget build(BuildContext context) {
    return PixelButton(
      label: widget.audio.muted ? 'SOUND OFF' : 'SOUND ON',
      fontSize: 11,
      color: const Color(0xFF2A3A8A),
      onTap: () {
        setState(() => widget.audio.toggleMute());
      },
    );
  }
}

class IntroOverlay extends StatelessWidget {
  final GameEngine engine;
  const IntroOverlay({super.key, required this.engine});

  @override
  Widget build(BuildContext context) {
    final Level lv = engine.level;
    final bool finale = lv.index == kLevelCount - 1;
    return ColoredBox(
      color: const Color(0xFF05051A),
      child: Center(
        child: FittedBox(
          fit: BoxFit.scaleDown,
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: <Widget>[
              Text(engine.worldName, style: pixelStyle(15, kPink, spacing: 4)),
              const SizedBox(height: 8),
              OutlinedText('WORLD ${worldLabel(lv.index)}', size: 46, fill: Colors.white, stroke: const Color(0xFF2A3A8A), strokeWidth: 8),
              const SizedBox(height: 6),
              Text(finale ? 'THE FINAL BRIDGE  ❤' : lv.name.toUpperCase(), style: pixelStyle(22, kGold, spacing: 3)),
              const SizedBox(height: 18),
              Row(
                mainAxisSize: MainAxisSize.min,
                children: <Widget>[
                  SpriteBox(Sprites.I.alexIdle, scale: 2.5),
                  const SizedBox(width: 14),
                  Text('x ${engine.lives}', style: pixelStyle(28, Colors.white)),
                ],
              ),
              if (finale) ...<Widget>[
                const SizedBox(height: 12),
                Text('Defeat the Grumbler. Reach the Princess.', style: pixelStyle(13, Colors.white70)),
              ],
            ],
          ),
        ),
      ),
    );
  }
}

class PauseOverlay extends StatefulWidget {
  final GameEngine engine;
  const PauseOverlay({super.key, required this.engine});

  @override
  State<PauseOverlay> createState() => _PauseOverlayState();
}

class _PauseOverlayState extends State<PauseOverlay> {
  @override
  Widget build(BuildContext context) {
    final GameEngine e = widget.engine;
    return ColoredBox(
      color: const Color(0xAA000010),
      child: Center(
        child: FittedBox(
          fit: BoxFit.scaleDown,
          child: PixelPanel(
            child: Column(
              mainAxisSize: MainAxisSize.min,
              children: <Widget>[
                OutlinedText('PAUSED', size: 34, stroke: const Color(0xFF3A0A0A), strokeWidth: 6),
                const SizedBox(height: 14),
                PixelButton(label: 'RESUME', fontSize: 18, onTap: e.togglePause),
                const SizedBox(height: 10),
                PixelButton(label: 'RESTART LEVEL', fontSize: 14, color: const Color(0xFF2A7A3A), onTap: e.restartLevelFromPause),
                const SizedBox(height: 10),
                PixelButton(
                  label: e.audio.muted ? 'SOUND: OFF' : 'SOUND: ON',
                  fontSize: 14,
                  color: const Color(0xFF2A3A8A),
                  onTap: () => setState(() => e.audio.toggleMute()),
                ),
                const SizedBox(height: 10),
                PixelButton(label: 'QUIT TO TITLE', fontSize: 14, color: const Color(0xFF6A2A2A), onTap: e.goToTitle),
              ],
            ),
          ),
        ),
      ),
    );
  }
}

class LevelClearOverlay extends StatelessWidget {
  final GameEngine engine;
  const LevelClearOverlay({super.key, required this.engine});

  @override
  Widget build(BuildContext context) {
    final GameEngine e = engine;
    return ColoredBox(
      color: const Color(0x88000010),
      child: Center(
        child: FittedBox(
          fit: BoxFit.scaleDown,
          child: PixelPanel(
            child: Column(
              mainAxisSize: MainAxisSize.min,
              children: <Widget>[
                OutlinedText('LEVEL CLEAR!', size: 36, stroke: const Color(0xFF8A1010), strokeWidth: 8),
                const SizedBox(height: 4),
                Text('WORLD ${worldLabel(e.levelIndex)}  -  ${e.level.name.toUpperCase()}', style: pixelStyle(13, kPink, spacing: 2)),
                const SizedBox(height: 14),
                Text('COINS   ${e.levelCoinsGot} / ${e.levelCoinTotal}', style: pixelStyle(18, kGold)),
                const SizedBox(height: 4),
                Text('SCORE   ${e.score.toString().padLeft(6, '0')}', style: pixelStyle(18, Colors.white)),
                const SizedBox(height: 16),
                PixelButton(
                  label: 'NEXT LEVEL ▶',
                  fontSize: 20,
                  onTap: e.nextLevel,
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}

class GameOverOverlay extends StatelessWidget {
  final GameEngine engine;
  const GameOverOverlay({super.key, required this.engine});

  @override
  Widget build(BuildContext context) {
    return ColoredBox(
      color: const Color(0xCC000010),
      child: Center(
        child: FittedBox(
          fit: BoxFit.scaleDown,
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: <Widget>[
              const OutlinedText('GAME OVER', size: 52, fill: Color(0xFFFF4D4D), stroke: Color(0xFF200000), strokeWidth: 9),
              const SizedBox(height: 8),
              Text('The Princess is still waiting for you...  ❤', style: pixelStyle(14, Colors.white70)),
              const SizedBox(height: 18),
              Row(
                mainAxisSize: MainAxisSize.min,
                children: <Widget>[
                  PixelButton(label: 'TRY AGAIN', fontSize: 20, onTap: engine.retryAfterGameOver),
                  const SizedBox(width: 18),
                  PixelButton(label: 'TITLE', fontSize: 20, color: const Color(0xFF2A3A8A), onTap: engine.goToTitle),
                ],
              ),
            ],
          ),
        ),
      ),
    );
  }
}

/// The 2nd-anniversary banner shown once Alex reaches the Princess.
class FinaleOverlay extends StatelessWidget {
  final GameEngine engine;
  const FinaleOverlay({super.key, required this.engine});

  @override
  Widget build(BuildContext context) {
    final EdgeInsets pad = MediaQuery.of(context).padding;
    return Stack(
      fit: StackFit.expand,
      children: <Widget>[
        Align(
          alignment: Alignment.topCenter,
          child: Padding(
            padding: EdgeInsets.fromLTRB(12 + pad.left, 10, 12 + pad.right, 0),
            child: FractionallySizedBox(
              heightFactor: 0.56,
              widthFactor: 0.92,
              child: TweenAnimationBuilder<double>(
                tween: Tween<double>(begin: 0.0, end: 1.0),
                duration: const Duration(milliseconds: 1400),
                curve: Curves.elasticOut,
                builder: (BuildContext context, double v, Widget? child) {
                  return Transform.scale(scale: math.max(0.01, v), child: child);
                },
                child: FittedBox(
                  fit: BoxFit.contain,
                  child: PixelPanel(
                    border: kPink,
                    padding: const EdgeInsets.symmetric(horizontal: 26, vertical: 14),
                    child: Column(
                      mainAxisSize: MainAxisSize.min,
                      children: <Widget>[
                        const OutlinedText(
                          'HAPPY 2ND ANNIVERSARY! ❤️',
                          size: 38,
                          fill: kGold,
                          stroke: Color(0xFF8A1030),
                          strokeWidth: 8,
                        ),
                        const SizedBox(height: 8),
                        Text(
                          'Two years of love, laughter & adventures.',
                          style: pixelStyle(15, Colors.white, spacing: 1),
                        ),
                        const SizedBox(height: 10),
                        Row(
                          mainAxisSize: MainAxisSize.min,
                          children: <Widget>[
                            const _CoinIcon(),
                            const SizedBox(width: 8),
                            Text('COINS COLLECTED:  ${engine.totalCoins}', style: pixelStyle(20, kGold, spacing: 1)),
                          ],
                        ),
                        const SizedBox(height: 8),
                        Text(
                          'Thank you for being my Princess.  - Alex',
                          style: pixelStyle(14, kPink, spacing: 1),
                        ),
                      ],
                    ),
                  ),
                ),
              ),
            ),
          ),
        ),
        Positioned(
          right: 18 + pad.right,
          bottom: 16,
          child: PixelButton(
            label: '↻ PLAY AGAIN',
            fontSize: 18,
            color: const Color(0xFFD83A6A),
            onTap: engine.replayFromStart,
          ),
        ),
      ],
    );
  }
}

class _CoinIcon extends StatelessWidget {
  const _CoinIcon();

  @override
  Widget build(BuildContext context) {
    return Container(
      width: 20,
      height: 24,
      decoration: BoxDecoration(
        color: kGold,
        borderRadius: BorderRadius.circular(10),
        border: Border.all(color: const Color(0xFFB36B00), width: 3),
      ),
    );
  }
}
