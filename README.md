---
pretty_name: Speech to text, Thích Nhật Từ (Vietnamese)
license: mit
language:
- vi
tags:
- buddhism
- benchmark
- speech
size_categories:
- n<1K
configs:
- config_name: default
  data_files:
  - split: test
    path: data/v1/test.jsonl
---

# Speech to text, Thích Nhật Từ (Vietnamese) benchmark

**Version:** 0.1.0 · **Maturity:** Example · **Task:** speech-to-text · **Scorer:** `scorer/score.py` 0.2.0

This benchmark measures how well a model writes down the Vietnamese speech of one teacher, Thích Nhật Từ.
It is **not ready to use**: 150 candidate clips are cut, but nobody has listened to them and nothing is transcribed.

## Data

- `review/sources.jsonl`: 20 candidate videos (24.4 hours), 0 with human-made Vietnamese subtitles.
- `review/clips.jsonl`: 150 candidate clips of 16 to 24 seconds (48 minutes) from 20 videos.
- `data/v1/test.jsonl`: one item per checked clip. Empty for now.
- `audio/`: the clips, 16 kHz mono FLAC. `python3 scripts/get_audio.py` can rebuild a missing clip from YouTube.

## Coverage target

About 150 kept clips of 16 to 24 seconds (50 minutes), from at least 12 videos.
Include formal teachings and questions and answers, older and newer recordings, and good and poor audio.

## How the clips are picked

By script, from the first 20 minutes of each video: cut at pauses, skipping the first minute, and kept only where Whisper detects Vietnamese and the voice matches the one heard in the most videos of this set.
The script can be wrong. Check that every kept clip really is Thích Nhật Từ, speaking Vietnamese.

## Sources

Found by searching YouTube on 23 December 2026 and filtering titles and channel names by script.
Nobody has watched them yet, so some may contain another speaker, chanting, a translation or another language.
The videos belong to their publishers and do not state an open license. See [License and credit](#license-and-credit) before you reuse the audio.

| Video | Channel | Title | Minutes | Subtitles |
|---|---|---|---|---|
| [fw5a4Y_38pg](https://www.youtube.com/watch?v=fw5a4Y_38pg) | Đạo Phật Ngày Nay | Vấn đáp: Những điều người mang thai nên biết - Thích Nhật Từ - TuSachPhatHoc.com | 76 |  |
| [GsRT-Wdzbr4](https://www.youtube.com/watch?v=GsRT-Wdzbr4) | Đạo Phật Ngày Nay | Vấn đáp: Tín ngưỡng thờ mẫu trong dân gian, phá giới và phá kiến - TT. Thích Nhật Từ | 90 |  |
| [S-uBvc-iSEE](https://www.youtube.com/watch?v=S-uBvc-iSEE) | Long Vien | Cát Bụi Tình Đời - Vấn đáp sau thuyết pháp - Giảng sư Thích Nhật Từ | 77 |  |
| [IIDNFrluKSU](https://www.youtube.com/watch?v=IIDNFrluKSU) | Đạo Phật Ngày Nay | Vấn đáp: Pháp Tu Nào Có Hiệu Quả Nhất ? - Thích Nhật Từ - TuSachPhatHoc.com | 70 |  |
| [8wfTvxU1AA8](https://www.youtube.com/watch?v=8wfTvxU1AA8) | Đạo Phật Ngày Nay | Vấn đáp: Thuyết luân hồi - Oan gia trái chủ - TT. Thích Nhật Từ | 52 |  |
| [-xi-Puhy8R8](https://www.youtube.com/watch?v=-xi-Puhy8R8) | Đạo Phật Ngày Nay | Q&A on Superstition - Thich Nhat Tu | 61 |  |
| [Z3gUZHw7KhU](https://www.youtube.com/watch?v=Z3gUZHw7KhU) | Đạo Phật Ngày Nay | Những Điều Không Nên Tin / TT. Thích Nhật Từ - Pháp Thoại Hay Nhất | 73 |  |
| [Qto_WF8ye74](https://www.youtube.com/watch?v=Qto_WF8ye74) | Thích Nhật Từ | Thầy Nhật Từ: Ba Điều Làm Nên Năm Mới An Vui 2026 | 8 |  |
| [ngqkJ5bptXE](https://www.youtube.com/watch?v=ngqkJ5bptXE) | Thích Nhật Từ | 🔴VẤN ĐÁP PHẬT PHÁP do Thầy Nhật Từ giảng giải trong Khóa tu Ngày An Lạc tại Chùa Giác Ngộ | 95 |  |
| [-8hnJEbvV-0](https://www.youtube.com/watch?v=-8hnJEbvV-0) | Thích Nhật Từ | ĐỒNG HÀNH PHỤNG SỰ – ĐỊNH HƯỚNG HOẰNG PHÁP CỦA TÔNG PHONG PHÁP PHÁI CHÙA GIÁC NGỘ TRONG NĂ | 71 |  |
| [sBMl8zOWXTU](https://www.youtube.com/watch?v=sBMl8zOWXTU) | Thích Nhật Từ | Vấn Đáp Phật Pháp: Thầy Nhật Từ Giải Mã Những Nghi Vấn Gai Góc Tại Trường Hạ Huyện Đất Đỏ | 89 |  |
| [l3TxtLoXlK8](https://www.youtube.com/watch?v=l3TxtLoXlK8) | Thích Nhật Từ | Pháp thoại: THẢN NHIÊN ĐỂ AN YÊN/ Thầy Nhật Từ | 72 |  |
| [au6uemuqWdg](https://www.youtube.com/watch?v=au6uemuqWdg) | Thích Nhật Từ | Pháp thoại: SỐNG TRỌN CHỮ HIẾU/ Thượng tọa Thích Nhật Từ giảng Chùa Quan Thế Âm (Lâm Đồng) | 56 |  |
| [JHGJRjIpQ8w](https://www.youtube.com/watch?v=JHGJRjIpQ8w) | Ngọc Xuyến  (  Giác  Diệp Đoan  ) | Dharma Talk: Venerable Thich Nhat Tu | 6 |  |
| [IPSo4oDZvRM](https://www.youtube.com/watch?v=IPSo4oDZvRM) | Đạo Phật Ngày Nay | The Four Noble Truths: The Buddha's Only Path - Thich Nhat Tu - ChuaGiacNgo.com | 79 |  |
| [joKyR_CPHIM](https://www.youtube.com/watch?v=joKyR_CPHIM) | Đạo Phật Ngày Nay | Mười hai mắt xích sự sống - TT. Thích Nhật Từ | 135 |  |
| [0zjkfoKjHdU](https://www.youtube.com/watch?v=0zjkfoKjHdU) | Đạo Phật Ngày Nay | Đối nhân xử thế - TT. Thích Nhật Từ | 115 |  |
| [1M8h9owKlyc](https://www.youtube.com/watch?v=1M8h9owKlyc) | Đạo Phật Ngày Nay | Sám Hối Nghiệp Chướng - Thích Nhật Từ -  Phần 1/2 | 57 |  |
| [Uk_z3D8lPcM](https://www.youtube.com/watch?v=Uk_z3D8lPcM) | Đạo Phật Ngày Nay | Vượt qua lo lắng - TT. Thích Nhật Từ | 98 |  |
| [NW00LUb1390](https://www.youtube.com/watch?v=NW00LUb1390) | Đạo Phật Ngày Nay | Six Types of Knowledge That Change Your Life (11/13/2010) - Venerable Thich Nhat Tu | 76 |  |

## Transcribe and check

1. Download this repo with its `audio/` folder.
2. In `review/transcripts.tsv`, listen to each clip. Put `y` in `keep` if only the teacher speaks Vietnamese in it. Fill in `setting`, `topic`, `audio_quality` and `transcript`.
3. Write what is said. Keep repeated words. Do not correct the grammar. A `draft`, taken from the video's subtitles where it has any, is only a starting point.
4. Run `python3 scripts/build_test.py`, then `python3 scripts/check.py`.

## Compare systems

```bash
python3 scorer/score.py --data data/v1/test.jsonl --predictions predictions.jsonl > scores.json
python3 scorer/compare.py systems/*.jsonl
```

`predictions.jsonl` has one line per item: `{"id": ..., "output": ...}`. Lower error rates are better. The main score is `wer`.

## License and credit

MIT for the code and lists in this repo. **The MIT license does not cover the audio.** The clips in `audio/` are short excerpts from public videos, shared here to test speech-to-text systems. The rights stay with their owners. If you own the rights to a clip and want it removed, open an issue in this repo. Transcribers and reviewers: none yet.
