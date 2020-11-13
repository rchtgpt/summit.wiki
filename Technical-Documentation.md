## Frontend
- We used the [React](https://reactjs.org/) framework to build our front-end.
- All the components were styled using the [react-bootstrap](https://react-bootstrap.github.io/) library.
- We used [Axios](https://www.npmjs.com/package/axios) to send post request to our [custom summarizer API](https://mlh-summarizer.herokuapp.com/).

## Backend
#### Medium API
The API endpoint provided by [Medium](https://medium.com/) looks like this
```js
https://api.rss2json.com/v1/api.json?rss_url=https://medium.com/feed/@${personUsername}
```
We convert our XML RSS feed to JSON format and then display it on our webpage.

#### Machine Learning 

- We used the [Latent Dirichlet Allocation](https://en.wikipedia.org/wiki/Latent_Dirichlet_allocation) (LDA) algorithm for summarizing the text. It used along with [Gibbs Sampling](https://en.wikipedia.org/wiki/Gibbs_sampling) technique. The combination of these two techniques combined together help us convert a document into a set of topics first and then select the sentences to be present in the summary through a probabilistic score.

- The implementation of the algorithm is done in Python. All NLP related tasks have been done with the help of the [Natural Language Toolkit](https://www.nltk.org/).

- Currently, the algorithm supports three kinds of summarisation: short, medium, and long. The user has to decide on which kind of summary should be provided by the code. The division of summary into these three kinds is carried out by manipulating the number of topics that are taken out of the document based on the choice provided by the user.

- The back-end has been hosted on [Heroku](https://heroku.com).