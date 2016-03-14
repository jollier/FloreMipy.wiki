interface IArticleDao {

	List<ArticleDto> findAllArticles();

	ArticleDto findArticleById(int id);

	ArticleDto findArticleByName(String name);
	
	ArticleDto createArticle(ArticleDto newArticle);
	
	void deleteArticle(ArticleDto articleDto);
	
	void updateArticle(ArticleDto articleDto);

//14/03

	List<ArticleDto> findAllArticlesByCategory(String category);


}