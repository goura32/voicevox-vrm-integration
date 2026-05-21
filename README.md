# VOICEVOX ENGINE + VRM アバター連携

ラジオ放送の内容要約を VRM キャラクターに喋らせる仕組みの仕様とドキュメント。

## 概要

このプロジェクトは以下の技術を使ってラジオ放送の要約を VRM キャラクターに喋らせることを目的としています：

1. **ラジオ放送ストリーミング** - JCBA FM ラジオ等のインターネットラジオからストリーミング放送を取得
2. **VOICEVOX ENGINE** - 取得したラジオ放送の要約テキストを音声合成
3. **VRM 3D アバター** - 合成した音声を再生しながらリップシンクと表情制御

## VRM 3D アバター仕様

VRM (vrm-c/vrm-specification) は glTF 2.0 ベースの 3D アバターモデル形式。VTuber、VR アバター、WebXR で広く使用される。

### ブラウザでの表示

```typescript
import { GLTFLoader } from 'https://cdn.jsdelivr.net/npm/three@0.160.0/examples/js/loaders/GLTFLoader.js';
import { VRM } from 'https://cdn.skypack.dev/three-vrm';
```

### 表情 (Expressions)

Universal Presets の 11 種：

| Preset 名 | 意味 | 用途 | 形状変形の中心 |
|------|------|------|------|
| `neutral` | デフォルト | リセット | none |
| `happy` | 喜び（表情が強い） | 喜び（より強い） | 目を細める、口を開ける |
| `angry` | 怒り | 怒りの表情 | 眉を上げる、口を下げる |
| `sad` | 悲しみ | 悲しみの表情 | 口を下げる、眉を上げる |
| `joy` | 喜び | 喜びの表情 | 目を開く、口を開く |
| `surprised` | 驚き | 驚いた表情 | 全てを開く |
| `funny` | 面白い | 面白い顔 | 眉毛と目を開く |
| `a` | 「あ」 | リップシンク音素 1 | 口を開く |
| `i` | 「い」 | リップシンク音素 2 | 口を横に開く |
| `u` | 「う」 | リップシンク音素 3 | 口を閉じる |
| `e` | 「え」 | リップシンク音素 4 | 口を横に開く（狭い） |
| `o` | 「お」 | リップシンク音素 5 | 口を円に開く |

three-vrm での制御：

```typescript
import { VRM } from '@vrms/sdk/vrm';

const vrm = vrmRef.value;
const preset = vrm.expressions.getUniversalPreset();

if (!preset) return;

// 1 種類を完全にする
vrm.expressions.setNormalizedWeight('happy', 1.0);

// 複数の表情を混合
vrm.expressions.setNormalizedWeight('happy', 0.5);
vrm.expressions.setNormalizedWeight('surprised', 0.3);

// neutral でリセット
vrm.expressions.setNormalizedWeight('happy', 0.0);
vrm.expressions.setNormalizedWeight('neutral', 1.0);
```

### リップシンクの仕組み

VOICEVOX の生成する音声の音量（RMS）をリアルタイムに解析し、VRM の BlendShape にマッピング：

| 音素 | BlendShape | リップシンク動作 |
|------|------------|----------|
| あ (a) | `a` | 口を開く |
| い (i) | `i` | 口を横に開く |
| う (u) | `u` | 口を閉じる |
| え (e) | `e` | 口を横に開く（狭い） |
| お (o) | `o` | 口を円に開く |

リップシンクの制御パターン：

```typescript
const expressions = vrm.expressions;
const universal = expressions.getUniversalPreset();

// 外部から音声認識結果に基づいて表情を更新
function applyLipSync(volume: number, phoneme: string) {
  const maxVolume = 1.0;
  const normalized = Math.min(volume / maxVolume, 1.0);

  // phoneme に応じて対応する BlendShape を活性化
  if (phoneme === 'a' || phoneme === 'u' || phoneme === 'o') {
    universal[phoneme as 'a' | 'u' | 'o'].normalizedWeight = normalized;
  } else if (phoneme === 'i' || phoneme === 'e') {
    universal[phoneme as 'i' | 'o'].normalizedWeight = normalized;
  } else {
    // 無音または他の音素は neutral に戻す
    universal['neutral'].normalizedWeight = normalized;
  }
}
```

### 物理演算・Collision

SpringBone は VRMC_vrm 内に統合。Collider は VRMC_vrm 内に統合。

### Pitfalls

1. **大きなバイナリファイル**: VRM は GLB 形式のバイナリで、通常 2MB〜20MB。git-lfs を使わない場合は URL リテラルで参照。
2. **VRM 1.0 の meta は deprecated**: glTF asset 内の VRMC_vrm_meta として存在する。
3. **Humanoid は VRM 1.0 でも必須だが glTF skeleton のボーン階層が異なる**可能性がある。
4. **Universal Preset が存在しない**: VRM 0.x の一部モデルは universal preset が未定義。`getUniversalPreset()` の戻り値の null チェックは必須。
5. **表情の値域**: `setNormalizedWeight(name, value)` の `value` は 0.0〜1.0。1.0 を超えてもエラーにならない（無視される）。
6. **表情の混合**: 複数表現を同時に適用すると、形状変形が加算される。ただし `neutral` は 1.0 でリセットできない（他の表情と併用できる）。
7. **材質色変更**: Custom expressions で colorMap + opacityMap + emissiveMap の変更がある場合、`VRMC_vrm_expr_multiframe_materials` が必要。

## VOICEVOX ENGINE の使い方

### エンジン構成

- **エンジン**: VOICEVOX Engine
- **バージョン**: 0.25.2
- **コア**: 0.16.0
- **API**: REST API (FastAPI)
- **ポート**: 50021

### スピーカー一覧（43名）

| 名前 | UUID (先頭8桁) | スタイル数 | バージョン |
|------|-------------|----------|----------|
| 四国めたん | 7ffcb7ce | 6 | 0.16.0 |
| ずんだもん | 388f246b | 8 | 0.16.0 |
| 春日部つむぎ | 35b2c544 | 1 | 0.16.0 |
| 雨晴はう | 3474ee95 | 1 | 0.16.0 |
| 波音リツ | b1a81618 | 2 | 0.16.0 |
| 玄野武宏 | c30dc15a | 4 | 0.16.0 |
| 白上虎太郎 | e5020595 | 5 | 0.16.0 |
| 青山龍星 | 4f51116a | 7 | 0.16.0 |
| 冥鳴ひまり | 8eaad775 | 1 | 0.16.0 |
| 九州そら | 481fb609 | 5 | 0.16.0 |
| もち子さん | 9f3ee141 | 6 | 0.16.0 |
| 剣崎雌雄 | 1a17ca16 | 1 | 0.16.0 |
| WhiteCUL | 67d5d8da | 4 | 0.16.1 |
| 後鬼 | 056c2f2 | 4 | 0.16.0 |
| No.7 | 044830d2 | 3 | 0.16.1 |
| ちび式じい | 468b8e94 | 1 | 0.16.0 |
| 櫻歌ミコ | 0693554c | 3 | 0.16.0 |
| 小夜/SAYO | a8cc6d22 | 1 | 0.16.0 |
| ナースロボ＿タイプＴ | 882a636f | 4 | 0.16.0 |
| †聖騎士 紅桜† | 471e39d2 | 1 | 0.16.0 |
| 雀松朱司 | 0acebdee | 1 | 0.16.0 |
| 麒ヶ島宗麟 | 7d1e7ba7 | 1 | 0.16.0 |
| 春歌ナナ | ba5d2428 | 1 | 0.16.0 |
| 猫使アル | 00a5c10c | 5 | 0.16.0 |
| 猫使ビィ | c20a2254 | 4 | 0.16.0 |
| 中国うさぎ | 1f18ffc3 | 4 | 0.16.0 |
| 栗田まろん | 04dbd989 | 1 | 0.16.1 |
| あいえるたん | dda4ade | 1 | 0.16.1 |
| 満別花丸 | 287aa49f | 5 | 0.16.1 |
| 琴詠ニア | 97a4af4b | 1 | 0.16.1 |
| Voidoll | 0ebe2c7d | 1 | 0.16.0 |
| ぞん子 | 0156da66 | 4 | 0.16.0 |
| 中部つるぎ | 4614a7de | 5 | 0.16.0 |
| 離途 | 3b91e034 | 2 | 0.16.0 |
| 黒沢冴白 | 0b466290 | 1 | 0.16.0 |
| ユーレイちゃん | 462cd6b4 | 5 | 0.16.0 |
| 東北ずん子 | 80802b2d | 1 | 0.16.0 |
| 東北きりたん | 1bd6b32b | 1 | 0.16.0 |
| 東北イタコ | ab4c31a3 | 1 | 0.16.0 |
| あんこもん | 3be49e15 | 5 | 0.16.0 |
| 夜語トバリ | d3be2066 | 4 | 0.16.0 |
| 暁記ミタマ | aca7de06 | 4 | 0.16.0 |
| 里石ユカ | cc7baa71 | 1 | 0.16.0 |

### 音声合成の基本的な流れ

```
GET /speakers → 話者一覧取得（speaker_uuid と style_id 対応）
POST /initialize_speaker → 音声モデル初期化
POST /audio_query → テキスト→AudioQuery
POST /synthesis → AudioQuery → audio/wav
```

### AudioQuery の構造

```json
{
  "accent_phrases": [
    {
      "moras": [
        {
          "text": "コ",
          "consonant": "k",
          "consonant_length": 0.0913,
          "vowel": "o",
          "vowel_length": 0.1464,
          "pitch": 5.6955
        },
        {
          "text": "ン",
          "consonant": null,
          "consonant_length": null,
          "vowel": "N",
          "vowel_length": 0.0711,
          "pitch": 5.8854
        }
      ],
      "accent": 6,
      "pause_mora": null,
      "is_interrogative": false
    }
  ],
  "speedScale": 1.0,
  "pitchScale": 0.0,
  "intonationScale": 1.0,
  "volumeScale": 1.0,
  "prePhonemeLength": 0.1,
  "postPhonemeLength": 0.1,
  "pauseLength": null,
  "pauseLengthScale": 1.0,
  "outputSamplingRate": 24000,
  "outputStereo": false,
  "kana": "コンニチワセカイ"
}
```

### AudioQuery フィールドの詳細

| フィールド | 型 | 説明 |
|------|------|------|
| `accent_phrases` | array | アクセント句のリスト（必須） |
| `speedScale` | number | 全体の話速（デフォルト: 1.0） |
| `pitchScale` | number | 全体の音高（デフォルト: 0.0） |
| `intonationScale` | number | 全体の抑揚（デフォルト: 1.0） |
| `volumeScale` | number | 全体の音量（デフォルト: 1.0） |
| `prePhonemeLength` | number | 音声の前の無音時間（デフォルト: 0.1） |
| `postPhonemeLength` | number | 音声の後の無音時間（デフォルト: 0.1） |
| `pauseLength` | number/null | 句読点などの無音時間（デフォルト: null） |
| `pauseLengthScale` | number | 句読点などの無音時間倍率（デフォルト: 1） |
| `outputSamplingRate` | integer | 音声データの出力サンプリングレート（デフォルト: 24000） |
| `outputStereo` | boolean | 音声データをステレオ出力するか否か（デフォルト: false） |
| `kana` | string | [読み取り専用] AquesTalk 風記法によるテキスト |

### AccentPhrase フィールドの詳細

| フィールド | 型 | 説明 |
|------|------|------|
| `moras` | array | モーラのリスト（必須） |
| `accent` | integer | アクセント箇所（必須） |
| `pause_mora` | object/null | アクセント句の末尾につく無音モーラ |
| `is_interrogative` | boolean | 疑問系かどうか |

### Mora フィードの詳細

| フィールド | 型 | 説明 |
|------|------|------|
| `text` | string | 文字 |
| `consonant` | string/null | 子音の音素（母音のみの場合は null） |
| `consonant_length` | number/null | 子音の長さ（秒） |
| `vowel` | string | 母音の音素 |
| `vowel_length` | number | 母音の長さ（秒） |
| `pitch` | number | 音高（周波数） |

### API エンドポイント一覧（39 端点）

| メソッド | エンドポイント | 説明 | レスポンス |
|------|------|------|------|
| GET | `/version` | エンジンバージョン | JSON |
| GET | `/core_versions` | コアバージョン一覧 | JSON |
| GET | `/speakers` | スピーカー一覧（43名） | JSON |
| GET | `/engine_manifest` | エンジンマニフェスト | JSON |
| GET | `/setting` | 設定情報 | JSON |
| GET | `/` | ポータルページ | HTML |
| POST | `/audio_query` | テキスト→AudioQuery | JSON |
| POST | `/audio_query_from_preset` | プリセット→AudioQuery | JSON |
| POST | `/accent_phrases` | テキスト→アクセント句 | JSON |
| POST | `/mora_data` | モーラデータ取得 | JSON |
| POST | `/mora_length` | モーラ音高設定 | JSON |
| POST | `/mora_pitch` | モーラ音高取得 | JSON |
| POST | `/synthesis` | テキスト→音声合成 | audio/wav |
| POST | `/cancellable_synthesis` | キャンセル可能合成 | audio/wav |
| POST | `/multi_synthesis` | 複数テキスト→音声合成 | 複数 audio/wav |
| POST | `/synthesis_morphing` | モーフィング合成 | audio/wav |
| POST | `/connect_waves` | 複数 WAV結合 | audio/wav |
| POST | `/initialize_speaker` | スピーカー初期化 | 204 No Content |
| GET | `/is_initialized_speaker` | 初期化状態確認 | bool |
| POST | `/singer_info` | 歌手情報 | JSON |
| POST | `/singers` | 歌手一覧 | JSON |
| POST | `/sing_frame_audio_query` | 歌声用 AudioQuery | JSON |
| POST | `/sing_frame_f0` | フレーム F0 | JSON |
| POST | `/sing_frame_volume` | フレーム音量 | JSON |
| POST | `/frame_synthesis` | フレーム合成 | audio/wav |
| POST | `/speaker_info` | スピーカー情報 | JSON |
| POST | `/user_dict` | ユーザー辞書一覧 | JSON |
| POST | `/user_dict_word` | ユーザー辞書単語追加 | JSON |
| POST | `/user_dict_word/{word_uuid}` | ユーザー辞書単語削除 | 204 No Content |
| POST | `/import_user_dict` | ユーザー辞書インポート | 204 No Content |
| POST | `/delete_preset` | プリセット削除 | 204 No Content |
| POST | `/add_preset` | プリセット追加 | JSON |
| POST | `/presets` | プリセット一覧 | JSON |
| POST | `/update_preset` | プリセット更新 | JSON |
| POST | `/validate_kana` | カナ検証 | bool |

## VRM + VOICEVOX 連携アーキテクチャ

### システム構成

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ JCBA FM      │    │ VOICEVOX     │    │ VRM Browser  │
│ Radio API    │───▶│ ENGINE       │───▶│ Three.js     │
│              │    │ :50021       │    │ Viewer       │
└──────────────┘    └──────────────┘    └──────────────┘
        │                              ▲
        │ 要約テキスト                 │ 音声 + リップシンク
        ▼                              │
┌──────────────┐    ┌──────────────┐  │
│ AI Summarizer│   │ Audio  Player │  │
│ (LLM)        │   │ (Web Audio)   │  │
└──────────────┘    └──────────────┘  │
                                      │
                              ┌────────▼───────┐
                              │ LipSync Engine  │
                              │ (音量→BlendShape)│
                              └────────────────┘
```

### 実装ステップ

1. **ラジオ放送の取得** - JCBA FM ラジオ API からストリーミングを取得
2. **要約テキストの生成** - LLM で放送内容を要約
3. **音声合成** - VOICEVOX ENGINE API で要約テキスト→audio/wav
4. **音声再生** - Web Audio API で Wav データを再生
5. **リップシンク** - PCM データの音量をリアルタイム解析
6. **VRM 表情制御** - 音量→BlendShape（a/i/u/e/o）にマッピング
7. **表情追加** - 文脈に応じた感情（happy/sad/angry等）

### LipSync Engine の実装

VOICEVOX ENGINE の音声合成結果（PCM/WAV）をリアルタイムで解析：

```typescript
// Web Audio API で分析
const audioContext = new AudioContext();
const source = audioContext.createMediaElementSource(audioElement);
const analyser = audioContext.createAnalyser();
analyser.fftSize = 256;

// フレームごとに音量を取得
function analyzeLipSync() {
  const dataArray = new Uint8Array(analyser.frequencyBinCount);
  analyser.getByteTimeDomainData(dataArray);
  
  // RMS 音量計算
  let sum = 0;
  for (let i = 0; i < dataArray.length; i++) {
    const x = (dataArray[i] - 128) / 128;
    sum += x * x;
  }
  const rms = Math.sqrt(sum / dataArray.length);
  
  // 音量 threshold に応じて BlendShape を更新
  if (rms > 0.05) {
    // 有音 → a/u/e/o の BlendShape を音量で制御
    const target = getCurrentPhoneme(dataArray);
    vrm.expressions.setNormalizedWeight(target, Math.min(rms * 5, 1.0));
  } else {
    // 無音 → neutral に戻す
    vrm.expressions.setNormalizedWeight('neutral', 1.0);
  }
  
  requestAnimationFrame(analyzeLipSync);
}

// 現在の音素を推定
function getCurrentPhoneme(data: Uint8Array): string {
  // 簡単な方法：FFT スペクトラムのピーク位置から推定
  // 実装はより高度な手法（MFCC や Cepstrum 解析）を使用
  return 'a'; // とりあえずデフォルト
}
```

## Pitfalls

1. **VOICEVOX synthesis の 500 エラー** - Docker CPU イメージでは音声モデルがデフォルトでロードされない。`POST /initialize_speaker?speaker={style_id}` で初期化が必要。
2. **大きなバイナリファイル**: VRM は GLB 形式のバイナリで、通常 2MB〜20MB。git-lfs を使わない場合は URL リテラルで参照。
3. **VRM 1.0 の meta は deprecated**: glTF asset 内の VRMC_vrm_meta として存在する。
4. **Humanoid は VRM 1.0 でも必須だが glTF skeleton のボーン階層が異なる**可能性がある。
5. **Universal Preset が存在しない**: VRM 0.x の一部モデルは universal preset が未定義。`getUniversalPreset()` の戻り値の null チェックは必須。
6. **表情の値域**: `setNormalizedWeight(name, value)` の `value` は 0.0〜1.0。1.0 を超えてもエラーにならない（無視される）。
7. **表情の混合**: 複数表現を同時に適用すると、形状変形が加算される。ただし `neutral` は 1.0 でリセットできない（他の表情と併用できる）。
8. **材質色変更**: Custom expressions で colorMap + opacityMap + emissiveMap の変更がある場合、`VRMC_vrm_expr_multiframe_materials` が必要。
9. **音声データのサンプリングレート**: VOICEVOX ENGINE のデフォルトは 24kHz。Web Audio API で再生する場合は適切なコンテキストで扱うこと。
10. **synthesis_morphing は 2 スピーカー必要**: 2 つの speaker_id を指定してモーフィング。

## リンク

- VOICEVOX ENGINE [GitHub](https://github.com/VOICEVOX/voicevox_engine)
- VOICEVOX エンジン API ドキュメント [https://voicevox.github.io/voicevox_engine/api/](https://voicevox.github.io/voicevox_engine/api/)
- VRM 仕様 ドキュメント [https://vrm.dev/](https://vrm.dev/)
- VRM BlendShape 仕様 [https://vrm.dev/en/univrm/blendshape/univrm_blendshape/](https://vrm.dev/en/univrm/blendshape/univrm_blendshape/)
- VRM アバター SDK [https://github.com/vrm-c/vrm-sdk](https://github.com/vrm-c/vrm-sdk)
- three-vrm [https://github.com/greengerong/three-vrm](https://github.com/greengerong/three-vrm)
- OpenViking VRM スキル（VRM 詳細仕様） 
