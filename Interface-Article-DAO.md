interface IArticleDao {

	List<ArticleDto> findAllArticles();

	ArticleDto findArticleById(int id);

	ArticleDto findArticleByName(String name);
	
	ArticleDto createArticle(ArticleDto newArticle);
	
	void deleteArticle(ArticleDto articleDto);
	
	void updateArticle(ArticleDto articleDto);

}