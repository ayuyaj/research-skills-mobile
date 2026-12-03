# Optional Python helpers (to run in Google Colab)

Offer these only if the student wants code. They run in Google Colab (free, opens in a phone browser, nothing to install; pandas, scikit-learn, networkx and matplotlib are already there). Each cell runs on its own.

Keyword matching and phrase counts are **sensitising aids**: they point to where to look. They never replace reading and interpretive coding, and a theme's importance is about meaning, not frequency.

## Getting transcripts into Colab

Name each transcript as a plain text file like `P01_transcript.txt` (one per participant, anonymised). Run this cell and pick the files when asked:

```python
from google.colab import files
uploaded = files.upload()   # choose P01_transcript.txt, P02_transcript.txt, ...
transcripts = {name.rsplit('.', 1)[0]: data.decode('utf-8')
               for name, data in uploaded.items() if name.startswith('P')}
if not transcripts:
    raise SystemExit("No transcripts uploaded. Expected files like P01_transcript.txt")
print(sorted(transcripts))
```

## 1. Keyword-based initial coding

Edit the codebook to match the student's own codes. Output: a table of sentences with matched codes, then code counts per participant.

```python
import pandas as pd

codebook = {
    'PEER_SUPPORT': ['colleague helped', 'learned from peers', 'informal mentoring',
                     'asked a friend', 'peer advice'],
    'ISOLATION': ['felt alone', 'no one to talk to', 'disconnected',
                  'on my own', 'nobody understands'],
    'INSTITUTIONAL_BARRIERS': ['red tape', 'bureaucracy', 'no support from admin',
                               'policy prevented', 'institutional resistance'],
}

def code_transcript(text, codebook):
    results = []
    for i, sentence in enumerate(text.split('.')):
        s = sentence.lower().strip()
        for code, keywords in codebook.items():
            for kw in keywords:
                if kw in s:
                    results.append({'sentence_num': i + 1, 'text': sentence.strip(),
                                    'code': code, 'keyword_match': kw})
    return pd.DataFrame(results, columns=['sentence_num', 'text', 'code', 'keyword_match'])

all_coded = []
for pid, text in transcripts.items():
    coded = code_transcript(text, codebook)
    coded['participant'] = pid
    all_coded.append(coded)
coded_data = pd.concat(all_coded, ignore_index=True)

print(coded_data.groupby(['participant', 'code']).size().unstack(fill_value=0))
coded_data.to_csv('coded_segments.csv', index=False)   # download from the Files panel
```

## 2. Recurring phrases (bigrams and trigrams)

Two- and three-word phrases that recur across all transcripts, with common filler words removed.

```python
from sklearn.feature_extraction.text import CountVectorizer

all_text = ' '.join(transcripts.values())
vec = CountVectorizer(ngram_range=(2, 3), stop_words='english', max_features=50)
counts = vec.fit_transform([all_text])
freq = sorted(zip(vec.get_feature_names_out(), counts.toarray()[0]),
              key=lambda x: x[1], reverse=True)
print("Top 20 phrases:")
for phrase, n in freq[:20]:
    print(f"  {phrase}: {n}")
```

## 3. Thematic network chart

Needs no uploads. Replace the themes with the student's own.

```python
import networkx as nx
import matplotlib.pyplot as plt

themes = {
    'Navigating Uncertainty': ['Ambiguous expectations', 'Shifting goalposts', 'Information gaps'],
    'Building Support Networks': ['Peer mentoring', 'Online communities', 'Cross-departmental allies'],
    'Identity Transformation': ['Role conflict', 'Impostor feelings', 'Growing confidence'],
}
G = nx.Graph()
for theme, subs in themes.items():
    G.add_node(theme, kind='theme')
    for s in subs:
        G.add_node(s, kind='sub')
        G.add_edge(theme, s)
# links between themes the analysis supports
G.add_edge('Ambiguous expectations', 'Impostor feelings')
G.add_edge('Peer mentoring', 'Growing confidence')

colors = ['#e74c3c' if G.nodes[n]['kind'] == 'theme' else '#3498db' for n in G]
sizes = [3000 if G.nodes[n]['kind'] == 'theme' else 1500 for n in G]
plt.figure(figsize=(14, 10))
nx.draw(G, nx.spring_layout(G, seed=42), with_labels=True, node_color=colors,
        node_size=sizes, font_size=9, font_weight='bold', edge_color='#bdc3c7', width=2)
plt.title("Thematic Network")
plt.savefig('thematic_network.png', dpi=300, bbox_inches='tight')
plt.show()
```

If the student pastes the output back, interpret it with them: which matches look like real instances of the code, which are false matches, and what the keyword list missed.
