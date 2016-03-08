List<ArticleDto> findAllArticles();

	ArticleDto findArticleById(int id);

	ArticleLightDto findArticleLightById(int id);

	List<ArticleLightDto> findAllArticlesLightByCategory(String category);

	List<ArticleLightDto> findAllArticlesLight();
	
	ArticleDto findArticleByName(String name);
	
	ArticleDto createNewArticle(ArticleDto newArticle);
	
	void ArticleDaoSave(Article article);