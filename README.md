# apprentice

Worked exercises from fast.ai's *Practical Deep Learning for Coders*, September
and October 2024. Six exercises, ending in a small arc of three that build on one
another.

Each is a derivative work: its notebook names the upstream material it is based
on, in its own opening cell. See `NOTICE` for the attribution and `LICENSE` for
the terms.

## The exercises

| Directory | Commits | Dates | What it is |
|---|---|---|---|
| `2409-bird` | 3 | 10–11 Sep | Creating an image classifier from your own data |
| `2409-cats` | 2 | 13 Sep | Saving a trained fastai model |
| `2409-patents` | 7 | 18–26 Sep | Tokenising, splitting, training and testing on a US patents dataset, uploaded to Hugging Face |
| `2410-titanic-dataset` | 17 | 30 Sep – 18 Oct | Preparing the Titanic dataset — twice, first from Kaggle and then from OpenML |
| `2410-titanic-model` | 16 | 7–22 Oct | A linear model, then a neural net, then a deep one, then rebuilt as a PyTorch module |
| `2410-titanic-xgboost` | 9 | 23–26 Oct | The same problem with gradient boosting, for comparison |

## The Titanic arc is one piece of work in three parts

`2410-titanic-dataset` and `2410-titanic-model` were worked on at the same time,
not one after the other — the dataset was still being reworked while the model
was training against it. That is why "Use dataset revision 1.0" and "Use latest
dataset revision" appear in the model's history: the dataset it consumed kept
moving, and each version was published to Hugging Face rather than passed around
as a file.

`2410-titanic-xgboost` then takes the finished dataset and asks whether gradient
boosting does better than the neural network did.
