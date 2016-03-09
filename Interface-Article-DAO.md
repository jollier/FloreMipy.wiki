interface IArticleDao {

	List<ArticleDto> findAllArticles();

	ArticleDto findArticleById(int id);

	ArticleLightDto findArticleLightById(int id);

	List<ArticleLightDto> findAllArticlesLightByCategory(String category);

	List<ArticleLightDto> findAllArticlesLight();
	
	ArticleDto findArticleByName(String name);
	
	ArticleDto createArticle(ArticleDto newArticle);
	
	void deleteArticle(ArticleDto articleDto);
	
	void updateArticle(ArticleDto articleDto);

}