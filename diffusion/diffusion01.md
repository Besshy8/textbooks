# Day1 環境構築

まずはじめに環境構築を行います。この教材はKCSの内部資料のため、計算資源はAICの計算資源を使います。
計算資源とは、AIが学習を行うための計算環境のことを指すと思っておけば大丈夫です。みなさんのPCやスマートフォンといったデバイスの発展は目覚ましく、確かに優れた計算能力を持っています。しかし、AIの学習や推論といったタスクの計算量はとても個人が持っているデバイスではこなすことができません。この教材では「AIC(AI・高度プログラミングコンソーシアム)」が保有している計算資源を利用します。これは慶應義塾大学の学生であれば無料で利用することができる計算資源です。

AIを学習する上で必要な計算資源の知識は「CPU」と「GPU」です。CPUというのは聞きなれた言葉かも知れませんが、GPUとは何でしょうか？GPUは、「Graphics Processing Unit」と呼ばれる特定の機能に特化したデバイスです。元はゲームをする際のレンダリングといった画像処理に特化したデバイスでしたが、機械学習が爆発的なブームになった2012年ごろから、その用途として機械学習が台頭し、今や機械学習においてはなくてはならない存在になりました。GPUは主に「行列演算」に特化したプロセッサで、高価なものは1000万円近くするものも存在します。比較的安価なGPUを個人で所有しているも一定いますが、この教材ではAICが貸し出している計算資源(サーバ)の中にあるGPUを使って機械学習を行いましょう。

この教材の最初の方はGPUを使いませんが、Python環境がすぐに使用可能になるのは便利なのでJupyterHubの環境構築を行います。

まずは以下の記事にしたがってAICサーバの利用申請を行なってください。

[JupyterHub申請マニュアル](https://keioaiconsortium.github.io/docs/jupyterhub_user_manual)


この申請は申請をしてから承認を得てユーザが作成されるまで数日時間がかかります。

次に、jupyterHubを起動できたら、以下のコードを貼り付けて実行をしてみてください。

```python
import numpy as np
import matplotlib.pyplot as plt

# ---- seeds
rng = np.random.default_rng(42)

# ---- data (2つのガウス混合)
def two_gaussians(n=4000, sep=2.5, std=0.35):
    n1 = n // 2
    x1 = rng.normal([-sep, 0], std, size=(n1,2))
    x2 = rng.normal([+sep, 0], std, size=(n - n1,2))
    x  = np.vstack([x1, x2]); rng.shuffle(x); return x

# ---- schedule (DDPM linear)
def make_schedule(T=200, b0=1e-4, b1=2e-2):
    betas = np.linspace(b0, b1, T)
    alphas = 1.0 - betas
    alpha_hat = np.cumprod(alphas)
    return betas, alphas, alpha_hat

# ---- forward noising
def q_sample(x0, t, alpha_hat):
    ah = alpha_hat[t]                         # (B,)
    eps = rng.normal(0, 1, size=x0.shape)
    x_t = np.sqrt(ah)[:,None]*x0 + np.sqrt(1-ah)[:,None]*eps
    return x_t, eps

# ---- DDIM(η=0) 1 step
def ddim_step(x_t, t, eps_pred, alpha_hat):
    ah_t  = alpha_hat[t]
    ah_t1 = alpha_hat[t-1] if t>0 else 1.0
    x0_hat = (x_t - np.sqrt(1-ah_t)*eps_pred) / (np.sqrt(ah_t)+1e-8)
    x_prev = np.sqrt(ah_t1)*x0_hat + np.sqrt(1-ah_t1)*eps_pred
    return x_prev

# ---- tiny linear model: [x_t(2), t_norm(1)] -> eps(2)
class LinearEps:
    def __init__(self): self.W = rng.normal(0, 0.02, size=(3,2)); self.b = np.zeros(2)
    def forward(self, xin): return xin @ self.W + self.b
    def step(self, xin, target, lr=1e-2, wd=0.0):
        B = xin.shape[0]
        y = self.forward(xin); diff = y - target
        loss = (diff**2).mean()
        gy = (2.0/B)*diff
        gW = xin.T @ gy; gb = gy.sum(0)
        if wd>0: loss += wd*(self.W**2).sum(); gW += 2*wd*self.W
        self.W -= lr*gW; self.b -= lr*gb
        return float(loss)

if __name__ == "__main__":
    # config
    T = 200; steps = 10000; bs = 256; lr = 1e-2

    # data & schedule & model
    x_data = two_gaussians(n=4000)
    _, _, alpha_hat = make_schedule(T)
    model = LinearEps()

    # train
    losses = []
    for s in range(1, steps+1):
        idx = rng.integers(0, x_data.shape[0], size=bs)
        x0  = x_data[idx]
        t   = rng.integers(0, T, size=bs)
        x_t, eps = q_sample(x0, t, alpha_hat)
        t_norm = (t/(T-1+1e-8))[:,None]
        xin = np.hstack([x_t, t_norm])
        loss = model.step(xin, eps, lr=lr)
        if s%1000==0: print(f"step {s}: loss {loss:.4f}"); losses.append(loss)

    # sample (DDIM, η=0)
    B = 2000
    x_t = rng.normal(0,1,size=(B,2))
    for tt in range(T-1, -1, -1):
        xin = np.hstack([x_t, np.full((B,1), tt/(T-1+1e-8))])
        eps_pred = model.forward(xin)
        x_t = ddim_step(x_t, tt, eps_pred, alpha_hat)

    # viz
    fig, axs = plt.subplots(1,3, figsize=(12,4))
    axs[0].scatter(x_data[:,0], x_data[:,1], s=4, alpha=0.5); axs[0].set_title("train data")
    xT = rng.normal(0,1,size=(2000,2))
    axs[1].scatter(xT[:,0], xT[:,1], s=4, alpha=0.5, c='tab:gray'); axs[1].set_title("prior noise")
    axs[2].scatter(x_t[:,0], x_t[:,1], s=4, alpha=0.7, c='tab:orange'); axs[2].set_title("DDIM samples")
    for ax in axs: ax.set_aspect("equal"); ax.grid(True, ls="--", alpha=0.3)
    plt.tight_layout(); plt.show()

```

これは、一番最初のDiffusionのソースコードになります。***これを今すぐに理解する必要はありません。次の章で丁寧に解説します。また、このコードを拡張する形で教材は進んでいくため、仮に次の章でも理解が十分でなくてもコードを何度も触っていく中で全体が見えていきます**。(もしわからないところがあれば先輩を捕まえて聞いてみてください。)


