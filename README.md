# Five gaps and two parallel passages in Iji shōkei (NIJL 300054995)

**Toni Mladenovski · EIT Networks LLC · 27 December 2026 · R01**

[Research note](Iji_Shokei_EIT_R01.pdf) · [Zenodo DOI](https://doi.org/10.5281/zenodo.25692444) · [ORCID](https://orcid.org/0009-0009-8343-662X) · [Register](Uncertainty_R01.csv)

This independent preprint asks whether two passages in the Chiba copy of 醫事捷徑 contain the same term. The evidence is stronger for a repeating form and the middle sign 鼠 than for the full reading 鼴鼠霜. The five gaps and 78 tentative spans are editorial marks of uncertainty. None is counted here as a confirmed error. The source edition is unchanged.

本研究札記比較千葉大學藏《醫事捷徑》兩處平行文。第二字可能是「鼠」，全詞「鼴鼠霜」仍待覆核。請保留疑讀，並參看原圖。論文末頁附中文核對表。

![Layers linking the contents, five gaps and two parallel passages](Chiba_EIT_Evidence_Map.svg)

## How to check the finding

1. Inspect [016L06](https://kokusho.nijl.ac.jp/biblio/300054995/canvas/15) and [060L07](https://kokusho.nijl.ac.jp/biblio/300054995/canvas/59). Compare the middle signs with the examples in [037R09](https://kokusho.nijl.ac.jp/biblio/300054995/canvas/36) and [050L09](https://kokusho.nijl.ac.jp/biblio/300054995/canvas/49).
2. Download [the interactive map](Chiba_EIT_Evidence_Map.html) and open it locally to switch languages and isolate layers. Depth distinguishes relationships in the diagram. It has no physical or quantitative meaning.
3. Open the [uncertainty register](Uncertainty_R01.csv) as UTF-8 and keep case IDs as text. The offset counts Unicode code points from zero in the unmodified column, including spaces and editorial signs. It points to the gap or opening marker. R03 and R04 describe our own triage and review. The nine reassessments cover cases 01–05, 18, 61, 75 and 81. The 74 remaining rows retain their earlier status. A blank candidate field makes no new proposal. The 17 open cases and 66 provisional cases all require human review.
4. For a counterexample or alternative, identify the column, strokes and witness. Follow the [edition’s own instructions](https://github.com/poplolioi11/chiba-300054995-iji-shokei/blob/v0.2.0/README.md#L56-L60) for corrections to the transcription. Historical terminology in the note has no clinical application here.

## Reproducing the measurements

Download all seven top-level files and check them together with `sha256sum -c SHA256SUMS.txt`. Extract [Iji_Shokei_Replication_R01.zip](Iji_Shokei_Replication_R01.zip). Check its contents from the replication directory with `sha256sum -c SHA256SUMS`.

Bring the following source files into a separate directory named input. The analysis performs no network requests.

- Put the [original v0.2.0 release asset](https://github.com/poplolioi11/chiba-300054995-iji-shokei/releases/tag/v0.2.0) in `input/edition/chiba-300054995-iji-shokei-v0.2.0.zip`. The automatically generated GitHub source archive has different bytes. The SHA-256 of the asset used was `a9aa20b930a78cd7e15f20d70fa999c3ddb33bda3a3be85d13fcc64e98309783`.
- Consult `replication/sources.tsv` for the 16 IIIF image links and digests. Save each original 4600-pixel-wide response as `input/scans/NNN.jpg`, using the three-digit frame in that table. Frame 016 corresponds to canvas 15. The code stops on a changed file.

Using Python 3.12.16, NumPy 2.3.5 and Pillow 13.0.0, run from the parent of replication. Use an empty output directory.

```sh
python3 -B replication/check.py input --output replay
for file in replication/*.tsv replication/*.json
do
  case "$file" in */rois.tsv) continue ;; esac
  cmp "$file" "replay/${file##*/}" || exit 1
done
```

The 40 manually selected windows are inputs in `rois.tsv`. Coordinates refer to the original image, starting at the upper left and excluding the right and lower boundaries. Tables contain all settings, primary ranks, 780 primary pairwise comparisons and the window shifts. In summary.tsv, “nearest” counts a target at rank one. “Complete” requires all targets to outrank all alternatives. Same-frame peers are excluded from the six opening-form searches, retaining all 27 controls. In the separate control exercise all same-frame candidates are excluded. The nine settings reuse the same images. Selection was exploratory and informed by the candidate readings. Environment, image decoding or floating-point differences may affect exact replay. The measurement script runs independently of all EIT decoders.

## Sources and permissions

- Chiba University Library, Inohana Branch, DIG-CBUL-10609, shelf 74399. [Kokusho 300054995](https://kokusho.nijl.ac.jp/biblio/300054995) · [10.20730/300054995](https://doi.org/10.20730/300054995). Images supplied by Chiba University Library and photographed by NIJL. [Collection terms](https://alc.chiba-u.jp/c-arc/#pl-policy).
- Chen-Yu Chu (曲宸宇), ed. (2026). *Iji shōkei — A Japanese Compendium of Medicine in Literary Chinese*, [v0.2.0](https://doi.org/10.5281/zenodo.25688096). The noted column identifiers, reference labels and marked positions follow this edition. Its original editorial contributions remain under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The register adds separate case IDs, assessments and comparison links. No scans or complete transcription are distributed.

AI assisted with comparisons, candidate readings, software, drafting and translation. The proposed readings await independent human review. The EIT SELF framework is a modern aid to interpretation. It supplies no historical evidence by itself.

© 2026 EIT Networks LLC. [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) applies to the original contribution only.

**Citation** — Mladenovski, Toni (2026). *Five gaps and two parallel passages in Iji shōkei (NIJL 300054995)*. R01, preprint. Zenodo. https://doi.org/10.5281/zenodo.25692444
